# Use case: A commuter bot that speaks up

**A chat bot for a commute: check once in the morning, then let a watch report
back instead of polling. Tool calls, resource subscriptions, and the rules the
bot has to follow when it passes an answer on.**

*For developers.*

## What we're building

A small bot in your team chat (Matrix, Slack, Telegram, whatever you already
run) for people who commute by train. Lena takes the S-Bahn from Mainz to
Frankfurt. At 07:00 she gets a short message from the bot:

- the next departures from her station, with platforms and delays;
- whether public transport in the region is running normally;
- any official weather warning in force.

Then the bot stays quiet **unless something changes**. If the region's late
share crosses a threshold, or a DWD warning comes into force, she gets a
follow-up.

That second half is the interesting part. Polling a departure board every two
minutes is wasteful and not fair use of a free endpoint. ViaFrei has a better
primitive: **watches**, reported through MCP resource subscriptions.

## The tools involved

| step | tool / method | arguments (example) |
|---|---|---|
| Morning board | `get_train_departures` | `{"station": "Mainz Hbf", "duration_min": 30, "limit": 8, "language": "de"}` |
| Is the region OK? | `check_transit_disruption` | `{"region": "Mainz", "window_min": 60, "language": "de"}` |
| Weather | `check_weather_warnings` | `{"place": "Mainz", "language": "de"}` |
| Open the watches | `watch_situation` | `{"kind": "region", "key": "<AGS prefix>", "hours": 3, "condition": {"late_share": 0.25, "min_trips": 20}}` |
| Be told | `resources/subscribe` | `{"uri": "viafrei://watch/<id>"}` |
| List / clean up | read `viafrei://watches`, call `stop_watch` | `{"watch_id": <id>}` |

## Step 1: connect

No key, no account. The endpoint speaks Streamable HTTP. With the official
TypeScript SDK:

```ts
import { Client } from "@modelcontextprotocol/sdk/client/index.js";
import { StreamableHTTPClientTransport } from "@modelcontextprotocol/sdk/client/streamableHttp.js";
import { ResourceUpdatedNotificationSchema } from "@modelcontextprotocol/sdk/types.js";

const client = new Client({ name: "pendel-bot", version: "0.1.0" });
await client.connect(
  new StreamableHTTPClientTransport(new URL("https://mcp.viafrei.de/mcp")),
);
```

`connect` performs the `initialize` handshake and sends
`notifications/initialized`. If you are on plain HTTP, the README's curl
sequence shows the same three steps by hand: `initialize`, read the
`mcp-session-id` response header, `notifications/initialized`.

## Step 2: the morning message

```ts
const board = await client.callTool({
  name: "get_train_departures",
  arguments: { station: "Mainz Hbf", duration_min: 30, limit: 8, language: "de" },
});

const region = await client.callTool({
  name: "check_transit_disruption",
  arguments: { region: "Mainz", window_min: 60, language: "de" },
});
```

Each result has two halves: `content` (text written to be read by a person,
ending in the source line) and structured data. For a chat bot, **post the text
as it comes.** It is already phrased for a human, it is in the language you
asked for, and it carries its attribution.

Set `language` on **every** call to the user's language (`de` or `en`). The
default is German, and an English user answered in German has been answered
wrongly.

If a station name is ambiguous (a bare "Hauptbahnhof"), the result is a
candidate list, not a guess. Show it, let the user pick, and use the `eva_no`
from the result for follow-ups. It skips the name lookup and is exact.

## Step 3: open a watch instead of polling

```ts
const watch = await client.callTool({
  name: "watch_situation",
  arguments: {
    kind: "region",
    key: regionKey,            // the AGS prefix check_transit_disruption returned
    hours: 3,
    condition: { late_share: 0.25, min_trips: 20 },
    language: "de",
  },
});
// the result names the watch, e.g. viafrei://watch/12
```

The six watch kinds, and where each key comes from:

| `kind` | `key` | take it from |
|---|---|---|
| `road` | `"A60"`, `"B9"` | the user's own words |
| `place` | `"Mainz"` | the user's own words |
| `region` | an AGS prefix | `check_transit_disruption` |
| `station` | a stop id | `get_train_departures` |
| `weather` | a DWD warncell | `check_weather_warnings` |
| `charger` | a charging site id | `find_charging_station` |

**Never construct an identifier key yourself.** A key nothing matches gives you
a watch that is valid and never fires. Call the read tool first and take the id
from its result. A condition key that belongs to another kind is refused by
name, so you will notice a mistake there straight away.

## Step 4: subscribe and relay

A watch exposes what it has reported as the resource `viafrei://watch/{id}`.
Subscribe, and the server sends `notifications/resources/updated` when the watch
reports something new:

```ts
client.setNotificationHandler(ResourceUpdatedNotificationSchema, async (n) => {
  const res = await client.readResource({ uri: n.params.uri });
  await postToChat(lena, res);   // keep the source lines, see below
});

await client.subscribeResource({ uri: "viafrei://watch/12" });
```

On the wire that is ordinary MCP:

```json
{"jsonrpc":"2.0","id":7,"method":"resources/subscribe","params":{"uri":"viafrei://watch/12"}}
```

and later, from the server, on the session's event stream:

```json
{"jsonrpc":"2.0","method":"notifications/resources/updated","params":{"uri":"viafrei://watch/12"}}
```

The SDK keeps that stream open for you. With raw HTTP, open it yourself as the
Streamable HTTP specification describes (a `GET` on the endpoint with the
session header and `accept: text/event-stream`).

Two more resources help with bookkeeping. `viafrei://watches` lists the watches
**this session** has open and when each expires. `stop_watch` ends one, by
`watch_id` or `uri`, when the user says "stop telling me".

## The rules your bot must follow

**1. Show the source line.** Every result ends with an attribution line. When
your bot forwards an answer, the line goes with it. Several of these licences
end when the condition is not met. Copy the line the server sent, not one from
a docs page: the real one includes the source URI the licence makes you keep.

**2. Reproduce `_meta.purposeNote` verbatim** when a result carries it. That
sentence is a legal condition of the data. Fuel prices carry one: they are
consumer information for the person who asked, and nothing else. Do not cache
them, put them in a channel digest, or chart them.

**3. Keep the share-alike figures together with their line.** The punctuality
numbers from `check_transit_disruption` come from DELFI under CC BY-SA. If your
bot recomputes or reshapes them, say into a weekly "punctuality league table",
the result is a derived work under the same licence. Posting the answer as it
came, with its line, is the simple path.

**4. Read `_meta.sources` to decide which licence applies,** not your guess
about which data a question touches.

## Good to know

- **Watches live in the session.** If the session ends (your process restarts,
  the connection drops for good), its watches are gone. A watch id from another
  session is not found. Re-open watches on reconnect.
- **Limits:** at most 10 watches per session, each for at most 24 hours (3 by
  default). A morning bot opens fresh watches each day.
- **ViaFrei sends nothing outside the session.** No e-mail, no SMS, no push.
  Your bot is the messenger. When it delivers, the source line goes too.
- **Region, not line.** `check_transit_disruption` answers for a region. "Is
  the S8 on time?" cannot be answered: there is no per-line realtime. Don't let
  your bot pretend otherwise.
- **The two watch tools are not read-only.** Every other tool carries
  `readOnlyHint`; `watch_situation` and `stop_watch` do not, because they change
  what the server will tell you later. A client may ask for confirmation.
- **Fair use.** No published request quota, so be a good citizen: serialise
  calls, do not fan out, do not load-test the endpoint. For a bot with many
  users, or anything that looks like volume, **get in touch first**: see
  [viafrei.de/en/business](https://viafrei.de/en/business) or open a
  [discussion](https://github.com/mavrovde/viafrei-mcp/discussions).

## Try it

```bash
claude mcp add --transport http viafrei https://mcp.viafrei.de/mcp
```

Then ask Claude Code: *"Watch the A60 and tell me when a closure clears."* Read
`viafrei://watches` to see it. Every other client:
**[[Connecting your assistant]]**.

## Next

- **[[Use case Embedding ViaFrei in a travel app]]** — the integration
  checklist for a full assistant.
- **[[Use case The commute that broke]]** — the same tools from the
  traveller's side.
- **[[Tools at a glance]]** — every `watch_situation` condition and its default.
