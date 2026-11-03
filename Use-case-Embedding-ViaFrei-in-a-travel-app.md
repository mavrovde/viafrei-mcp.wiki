# Use case: Embedding ViaFrei in a travel app

**You have a travel-planning assistant or a chat app with an LLM inside. You
want it to know whether the A9 is jammed, when the next ICE leaves and which
city needs a sticker. Here is the shortest honest path, and the contract your
app has to keep.**

*For developers.*

## The scenario

You are building "Weekend Away", a chat-first trip planner. A user types
*"Saturday to Bamberg, car or train?"* and your model has to answer with real
data, not with a confident hallucination about German rail.

ViaFrei is a hosted MCP server. You connect to one endpoint, and the model gets
tools for traffic, road status, roadworks, departures, station lifts, regional
punctuality, weather warnings, driving rules, parking, charging, fuel and
places. No key. No account. No data plumbing on your side.

## Connect it

**During development** you probably want it in your own assistant first, to
see how the tools behave. From the README:

Claude Code:

```bash
claude mcp add --transport http viafrei https://mcp.viafrei.de/mcp
```

VS Code (`.vscode/mcp.json`):

```json
{ "servers": { "viafrei": { "type": "http", "url": "https://mcp.viafrei.de/mcp" } } }
```

Cursor, or any client with an `mcpServers` file that takes a `url`:

```json
{ "mcpServers": { "viafrei": { "url": "https://mcp.viafrei.de/mcp" } } }
```

Claude Desktop's config file (stdio only, so it goes through the bridge; needs
Node 22+):

```json
{ "mcpServers": { "viafrei": { "command": "npx", "args": ["-y", "viafrei"] } } }
```

**In your app**, use an MCP client library. Python, with the official SDK:

```python
from mcp import ClientSession
from mcp.client.streamable_http import streamablehttp_client

async with streamablehttp_client("https://mcp.viafrei.de/mcp") as (read, write, _):
    async with ClientSession(read, write) as session:
        await session.initialize()
        tools = await session.list_tools()          # hand these to your model
        result = await session.call_tool(
            "check_road_status", {"road": "A73", "language": "en"}
        )
```

Or with no SDK at all: it is JSON-RPC over HTTP. `initialize`, keep the
`mcp-session-id` header, send `notifications/initialized`, then `tools/list`
and `tools/call`. The README has the full curl sequence.

## Let the model choose

The tool descriptions are written for models. Each one says when to use it
**and when not to**, and names the right tool instead. In practice that means
you can hand `tools/list` to your model as it is. A few examples of how
"Weekend Away" questions land:

| the user types | the model should call |
|---|---|
| *Saturday to Bamberg, car or train?* | the prompt `compare_travel_options` with `origin`, `destination`, `when` |
| *Is the A73 open this weekend?* | `check_road_status` with `road: "A73"`, `horizon_days: 3` |
| *Any roadworks on the A3 between now and Sunday?* | `find_roadworks_ahead` with `road: "A3"`, `from`, `to` |
| *When does the next train leave Nürnberg Hbf?* | `get_train_departures` with `station: "Nürnberg Hbf"` |
| *When does the bus go from Bamberg, ZOB on Sunday morning?* | `get_departures` with `stop: "Bamberg, ZOB"`, `when` — planned times, with a live delay where one is held |
| *Is the lift at Bamberg station working? I use a wheelchair.* | `check_station_facilities` with `station: "Bamberg"` |
| *Do I need a sticker to drive into Munich?* | `get_driving_rules` with `topic: "lez"`, `city: "München"` |
| *CCS charger with 150 kW near Würzburg?* | `find_charging_station` with `place: "Würzburg"`, `connector: "ccs2"`, `min_power_kw: 150` |

**Use the prompts.** Nine ready-made recipes (`plan_departure`,
`compare_travel_options`, `plan_commute`, `plan_arrival_parking`,
`plan_fuel_stop`, `prepare_car_trip` and others) choose the tools and the order
for you. Fetch one with `prompts/get` and its arguments, and pass the returned
messages to your model. For the "car or train?" question, that is one call
instead of a prompt-engineering session.

## The integration checklist

**Language.** Every tool takes `language` (`de` or `en`). Set it on every call
to the user's language. Place names, station names and road numbers stay as
they are; in English the German term is kept in brackets.

**Ambiguity is an answer.** There are about twenty Neustadts. When a name fits
several places, a tool returns candidates instead of guessing. Show them, let
the user pick, and reuse the exact identifier (`eva_no` for stations, `stop_id`
for stops) on the follow-up. To pin a name once and reuse its coordinate, read
`viafrei://place/{query}`.

**Pagination.** `check_autobahn_traffic` can return a `_meta.nextCursor`. Pass
it back as `cursor` for the next page.

**Errors.** A tool that cannot answer says why in the text, for example "I
cannot resolve that station" versus "no facilities reported". Those mean
different things for a retry. Pass the sentence on rather than replacing it
with "something went wrong".

**Read-only hints.** Every tool except the two watch tools is annotated
`readOnlyHint` and `idempotentHint`, so your client can run them without a confirmation step. The
two watch tools are not, because they change what the server will report later.

## What your UI must show

This is the part that is not optional.

1. **The attribution line.** Every result ends with one. Render it next to the
   answer, visibly, not behind a tooltip three clicks away. Several of the
   licences behind these answers end when the condition is not met. Use the
   line the server sent: it includes the source URI the licence makes you keep.
2. **`_meta.purposeNote`, verbatim,** whenever a result carries it. It is a legal
   condition of the data, not a caption.
3. **Fuel prices are for the person who asked.** MTS-K prices are consumer
   information only. Show them to the user who asked, for their decision. Do not
   cache them into a price table, build a "cheapest in town" leaderboard, chart
   them or ship them to another service. If your product needs that, this is not
   the data for it.
4. **Share-alike travels.** Regional punctuality comes from DELFI under CC BY-SA.
   Showing it with its line is fine. Recomputing or reshaping it into your own
   statistic makes that statistic CC BY-SA too.
5. **OpenStreetMap results are ODbL 1.0.** Showing an address to a user is
   ordinary use. Building your own database from address or POI results brings
   the share-alike and the § 4.6 offer with it (see `viafrei://addresses`).

The authoritative register is the resource `viafrei://attribution`. Read
`_meta.sources` on each result to know which sources actually answered.

## Good to know

- **No journey planner.** There is no "from A to B with changes" answer. A
  departure board is not a timetable search. Your app should not pretend
  otherwise. The **[[Roadmap]]** says what is intended.
- **Departure windows.** `get_train_departures` covers railway stations, with
  live delays, up to 2 hours ahead and at most 15 rows. `get_departures`
  covers any stop (bus, tram, U-Bahn, S-Bahn, train, ferry) with **planned** times
  from the national timetable and a live delay or cancellation per row where one
  is held, up to 3 days ahead and 15 rows per call. Route a railway station's
  trains now or later today to `get_train_departures`, and everything else —
  another day, a bus, a tram — to `get_departures`.
- **No forecast, no tickets, no fares.** Weather means official warnings.
- **Traffic covers motorways and federal roads everywhere, and city streets and
  Landesstraßen where the city or Land publishes its own feed (Berlin, Hamburg
  and Köln among them; `viafrei://coverage` lists them all).**
- **Parking free counts only where published.** Most German parking publishes no
  live occupancy. "No count" is unknown, never full. Each `find_parking` list
  holds at most 10 sites, and share-alike sources (ODbL, CC BY-SA) come back as a
  separate list with their own attribution. Render them as separate lists; don't
  merge them into one "closest N".
- **Fair use.** No published quota, no SLA, no uptime promise. It is free while
  the service stabilises. Serialise calls, do not loop the fuel tools, never
  load-test. For production traffic at volume, **get in touch first**:
  [viafrei.de/en/business](https://viafrei.de/en/business) or a
  [discussion](https://github.com/mavrovde/viafrei-mcp/discussions).
- **Wrong answer?** Use the
  [*A tool answered badly*](https://github.com/mavrovde/viafrei-mcp/issues/new?template=answer.yml)
  template. A confident wrong answer is the one failure the server cannot see.

## Try it

```
https://mcp.viafrei.de/mcp
```

Every client, every transport, and how to check it worked:
**[[Connecting your assistant]]**. Prefer a directory? ViaFrei is listed on
[Smithery](https://smithery.ai/servers/viafrei/viafrei).

## Next

- **[[Use case A commuter bot that speaks up]]** — watches and resource
  subscriptions in code.
- **[[Use case Building a local guide agent]]** — names to coordinates and
  back, under the ODbL.
- **[[Tools at a glance]]** — parameters and limits.
