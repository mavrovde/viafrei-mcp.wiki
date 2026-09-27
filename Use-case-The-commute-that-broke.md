# Use case: The commute that broke

**A departure board, a region's punctuality, and the one question that decides
whether a station is usable at all: does the lift work?**

## The situation

07:40 on a Thursday. Someone is standing at Köln Hbf with a pushchair. Their
usual train is not on the board where they expected it, the platform display is
cycling through apologies, and they have to decide in the next two minutes
whether to wait, walk, or give up and drive.

Three questions, and only the first is the obvious one:

1. What actually leaves in the next twenty minutes, and how late is it?
2. Is this one bad train, or is the whole region having a morning?
3. If the platform changes, can they **get to** the new platform — with a
   pushchair, a wheelchair, or a suitcase, a broken lift is not an inconvenience,
   it is a closed door.

## What you ask

> Welche Züge fahren in den nächsten 20 Minuten ab Köln Hbf, und läuft der
> Nahverkehr hier normal?

> Is the lift at Köln Hbf working? I have a pushchair.

The matching prompt is **`plan_commute`** — `from_station: "Köln Hbf"`,
`to_station: "Düsseldorf"`, `when: "in 20 minutes"`. It pulls the departures and
the region's punctuality in one recipe. Note what `to_station` is and is not: it
only picks the right departures out of the board. There is **no journey planner
here** — see **[[Roadmap]]**.

## Which tools answer it, and why

### 1. The board — `get_train_departures`

```json
{ "station": "Köln Hbf", "duration_min": 20, "limit": 10, "language": "de" }
```

Pass the station name **as the person said it**. `"Köln Hbf"`, `"Munich
Central"`, `"Frankfurt (Main) Hbf"` all work; English names and "central station"
are understood. If the name fits several stations the result comes back as a
list rather than a guess, and you ask which one.

You get time, line, destination, platform, delay and cancellations. Window is
5–120 minutes (default 60), at most 15 departures — above that is refused,
because a departure board is something a person reads and not a dataset.

Two arguments worth knowing:

- **`eva_no`** — the station's EVA number, 6–8 digits. When a previous result
  gave you one, pass it instead of the name: it skips the lookup and is exact.
  This is the right way to answer a follow-up about a station the conversation
  has already pinned.
- **`when`** — an ISO-8601 instant *with an offset*. Leave it out for "now",
  which is what almost every question means. Times in the answer are
  Europe/Berlin whatever you pass.

### 2. Is it just me? — `check_transit_disruption`

```json
{ "region": "Köln", "window_min": 60, "language": "de" }
```

This is the tool that separates "my train is late" from "the region is having a
morning". It returns, for one German region: the share of distinct trips that
were more than 5 minutes late at least once, the trips with a cancelled stop, the
**trend against the previous window of the same length**, and how many trips that
rests on — so you can tell a real signal from three buses.

`window_min` is 5–120 (default 60): 60 means "the last hour against the hour
before". Short window for *right now*, long window for *has today been bad*.

`region` is free text — a Bundesland (`"Bayern"`, `"Nordrhein-Westfalen"`), a
city (`"Hamburg"`, `"Köln"`) or a Kreis (`"Landkreis Fulda"`). A town inside a
Kreis is reported as that Kreis, and the result says so.

**Be precise with your users about the scope.** This is a region-wide aggregate
and nothing else. There is no per-line realtime: "is the S1 on time" cannot be
answered, and an agent that pretends otherwise is inventing. The region's figures
*are* the answer.

### 3. The door that decides everything — `check_station_facilities`

```json
{ "station": "Köln Hbf", "facility": "elevator", "language": "de" }
```

For each lift or escalator: which one it is, where it is, its state — **in
service / out of service / unknown** — and the operator's own explanation of why.
Out-of-service equipment is listed **first**, and the counts in the summary always
cover *all* of them, so a shortened list can never hide a broken lift.

Pass `facility` only when the person named the equipment itself ("Aufzug",
"Rolltreppe", "lift", "escalator"); `any` (the default) reports both.

`eva_no` works here too — and a departure board result gives you one, so the
natural two-step is board first, then facilities by number.

#### What "step-free" actually means here

This is where an agent has to be careful, because a wrong answer costs somebody
their journey.

- **Three states, not two.** `unknown` is not `in service`. If your product
  renders unknown as a green tick, you have promised a lift you have not
  checked. Say "no status published for this one" and let the person decide.
- **"Out of service" is a fact about equipment, not about a route.** A station
  with one broken lift may still be step-free by another path; a station with
  every lift working may still have a step somewhere the feed knows nothing
  about. The tool reports equipment state and the operator's explanation — that
  is the honest ceiling of what it can tell a wheelchair user or a parent with a
  pushchair. Do not synthesise a "step-free route" out of it.
- **A station missing from the station directory answers "I cannot resolve that
  station"**, not an empty facility list. That distinction matters when you are
  deciding whether to retry: an empty list means no facilities reported, an
  unresolved name means ask again.

### 4. Be told instead of asking again — `watch_situation`

If the answer is "wait ten minutes and see", stop polling:

```json
{
  "kind": "station",
  "key": "de:14612:28",
  "hours": 2,
  "condition": { "delay_min": 15 },
  "language": "de"
}
```

`kind: "station"` watches **one public-transport stop by its DHID** and reports
when departures run late past the threshold (`delay_min`, default 10). Or watch
the whole region:

```json
{ "kind": "region", "key": "14612", "hours": 3,
  "condition": { "late_share": 0.3, "min_trips": 20 }, "language": "de" }
```

`kind: "region"` takes an **AGS prefix** and reports when the share of late trips
crosses the threshold; `min_trips` is the noise floor below which a share means
nothing.

The watch lives in **this conversation**. At most 10 watches, 24 hours each; three
hours by default. It reaches **no inbox and no phone** — if someone asks for an
e-mail or an SMS, say plainly that the service cannot send one. `stop_watch` ends
it, by `watch_id` or by `uri`; `viafrei://watches` lists what is running, and
`viafrei://watch/{id}` is one of them, subscribable.

### 5. Give up and drive?

Then it is a different page — **[[Use case Driving Munich to Berlin]]** — or the
`compare_travel_options` prompt, which puts the motorway side and the rail side in
two paragraphs a person can actually compare.

## What you get back

Departures as a board a human can read, with delays and platforms; the region as
figures with a trend and a trip count behind them; facilities as a list with
out-of-service first and a summary that counts all of them. Times in
Europe/Berlin. The answer in the language of the question.

## Attribution — what you owe

**This page carries the share-alike obligation.** Read this before you put a
punctuality number on a screen.

- **Departures and station data** come from Deutsche Bahn AG via the DB API
  Marketplace under **CC BY 4.0**:
  `Fahrplandaten: Deutsche Bahn AG, DB API Marketplace, CC BY 4.0, bearbeitet (…)`
  and `Bahnhofsdaten: …`. Lifts and escalators come from the same publisher and
  licence: `Aufzüge und Fahrtreppen: Deutsche Bahn AG, DB API Marketplace, CC BY
  4.0, bearbeitet (…)`. Show the lines the server sent — the real ones carry the
  source URI, which the licence makes you keep.
- **The punctuality figures come from DELFI e.V. under CC BY-SA 4.0** —
  `Echtzeitdaten: DELFI e.V. via Mobilithek, CC BY-SA 4.0`. Share-alike, and the
  obligation **travels**:
  - anything you derive from it — a table of delays, a punctuality figure, a
    screen that reuses the numbers — has to be offered under CC BY-SA 4.0 too;
  - you may **not blend it into a work you publish under a different licence**,
    which in practice means do not merge a DELFI delay with data you hold under a
    non-compatible licence and ship the mixture;
  - the attribution line stays with it.

  If share-alike is not what you want for your product, keep the DELFI-derived
  paragraph separate — which is exactly why the `plan_commute` and
  `compare_travel_options` prompts put the punctuality figures in their own
  paragraph with their own attribution.

If a station or region name was resolved from OpenStreetMap rather than the
server's gazetteer, the result also names `osm` in `_meta.sources` and carries
`OSM-Standortdaten: © OpenStreetMap-Mitwirkende, ODbL 1.0`. Read the answer, not
the question, to know.

Full register:
[`SOURCES.md`](https://github.com/mavrovde/viafrei-bridge/blob/main/SOURCES.md)
and `viafrei://attribution`.

## Next

- **[[Use case Fleet and logistics briefings]]** — watches at scale.
- **[[Tools at a glance]]** — the `watch_situation` kinds and their conditions.
- **[[Roadmap]]** — why there is no A-to-B answer yet.
