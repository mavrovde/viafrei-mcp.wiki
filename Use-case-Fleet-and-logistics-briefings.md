# Use case: Fleet and logistics briefings

**An agent that hands a dispatcher one page at 05:30: five motorways in one call,
the weather warnings that will change the plan, and watches that report back
instead of being polled. Plus the one rule on this page that is a licence
condition rather than advice.**

> **Read the fuel section before you design anything.** MTS-K fuel prices may not
> be redistributed in any form, and a stored, circulated morning report is exactly
> the shape that turns a lookup into redistribution. It is the last section on
> this page and it is the most important one.

## The situation

A regional haulier with a dozen vehicles. Every morning the dispatcher wants to
know, before the drivers do:

1. What is happening on the corridors the fleet uses today.
2. Whether any of them is actually closed, now or in the next few days.
3. Which planned roadworks will bite this week.
4. Where the weather will cause trouble.
5. What changed since yesterday, without anyone refreshing a page.

That is a briefing, and it is four tool calls plus a handful of watches.

## What you ask

The agent's own instruction, not a human question:

> Every weekday at 05:30, brief the fleet's corridors: A1, A2, A3, A45, A57. Flag
> any closure in the next three days. List roadworks starting this week on each of
> them. Check DWD warnings at level 2 or above for the depots. Open a watch on any
> road currently restricted and tell me when it clears.

## Which tools answer it, and why

### 1. Five roads, one call — `check_autobahn_traffic`

```json
{
  "roads": ["A1", "A2", "A3", "A45", "A57"],
  "kinds": ["warning", "closure", "roadworks"],
  "limit": 50,
  "language": "de"
}
```

**Five motorways is the per-call maximum, and it is the point of the tool.**
Results are grouped per road in the order you list them, and within a road jams
come first, then closures and roadworks. `limit` is across *all* roads (1–50), so a
five-road briefing wants a high limit or it will truncate the last road.

Fleet corridors do not fit in five roads, so plan for pagination and batching:

- Batch the roads five at a time. Each call is independent.
- When a result carries `_meta.nextCursor`, pass it back as `cursor` for the next
  page. Loop until there is no cursor.
- The data is **~5 min old**, which the tool states itself. A briefing generated
  at 05:30 is a 05:25 picture, and saying so in the briefing is better than
  implying it is live.

### 2. Is it open — `check_road_status`, once per road

```json
{ "road": "A45", "horizon_days": 3, "language": "de" }
```

One road per call, up to 14 days ahead, at most 11 entries. This is the only tool
that reaches the **planned-works** data, which is filed by road — so `road` is the
argument that matters, not `place`.

Closures come first, then restrictions in force, then planned works. For a fleet
briefing `horizon_days: 3` is the right default; raise it for a weekly plan.

Note it is a different question from the one above. `check_autobahn_traffic`
answers *what is reported this minute*; `check_road_status` answers *is this road
passable*, including a closure announced for tonight or the weekend or carrying no
time word at all.

### 3. Roadworks for the week — `find_roadworks_ahead`

```json
{ "road": "A3", "from": "2026-10-26", "to": "2026-11-01", "limit": 20, "language": "de" }
```

One road or place per call — a motorway, a Bundes- or Landesstraße where the Land
publishes its works (Niedersachsen, Baden-Württemberg, Mecklenburg-Vorpommern,
Sachsen, Thüringen; in Bayern Bundesstraßen), or a city's streets by `place` —
window at most 92 days, at most 20 sites ordered by planned start. Resolve *"this
week"* into real dates yourself — the argument takes `YYYY-MM-DD`.

Every site it found is in the structured result; the readable text prints the
first ten and says how many more there are. An agent should read the structured
half, not the prose, or it will silently drop sites eleven and up.

### 4. Weather that changes the plan — `check_weather_warnings`

```json
{ "place": "Duisburg", "min_level": 2, "language": "de" }
```

DWD levels, the DWD's own names: **1** = Wetterwarnung, **2** = Markante
Wetterwarnung, **3** = Unwetterwarnung, **4** = Warnung vor extremem Unwetter;
**0** also brings the Vorabinformation. `min_level: 2` is a sensible fleet floor —
level 1 is noise for a dispatcher, level 3 is a re-plan.

The result carries the area, the local validity window and the **official text
unaltered**. It says so when the data is not current, rather than reporting an
all-clear it cannot stand behind — surface that sentence, because "no warnings"
and "we could not check" are very different inputs to a dispatch decision.

One call per depot or per delivery region. It takes `place` or `lat`+`lon`.

### 5. Lorry parking along the corridor — `find_parking`

```json
{ "road": "A3", "kind": "truck", "limit": 10, "language": "de" }
```

`road` covers the whole motorway and `radius_km` is ignored when you pass it.
Give `road` **or** `place` **or** `lat`+`lon`, never two.

What comes back today is motorway lorry parking and unclassified sites, with total
spaces and — **where the operator publishes it** — how many are free now and how
old that reading is. Two honest notes for a dispatcher UI:

- **No "free now" means the operator publishes no count, not that it is full.**
  Render the absence as "no count published".
- `only_with_free_spaces: true` keeps only facilities whose operator publishes
  live occupancy *and* currently reports a space, and the result says how many
  were dropped. Use it only when somebody insists — otherwise it hides most of
  Germany.
- Town car parks (`kind: "car_park"`) answer from the city and operator feeds
  that publish them. Where a city publishes positions only, there is no count —
  say so rather than promise a free space.
- For a lorry's route through a town, `check_road_status` with
  `vehicle: "lorry"` names height, weight and through-traffic limits and priority
  routes where a city or region publishes them (NRW, Bremen, Frankfurt RheinMain,
  Köln, Dresden and Hamburg among them).

### 6. Stop polling — `watch_situation` and `stop_watch`

This is what turns a daily briefing into a live desk. For each road the briefing
found restricted:

```json
{
  "kind": "road",
  "key": "A45",
  "hours": 12,
  "condition": { "event": "reopen" },
  "language": "de"
}
```

`kind: "road"` watches one motorway or federal road and reports a closure or
restriction **appearing or clearing**. `condition.event` is `any` by default;
`reopen` reports only the clearing, which is usually what a dispatcher waiting on
a corridor wants.

Around a depot rather than along a road:

```json
{ "kind": "place", "key": "Duisburg", "hours": 12,
  "condition": { "radius_km": 40 }, "language": "de" }
```

`kind: "place"` reports road restrictions appearing within the radius (default
25 km).

And for weather:

```json
{ "kind": "weather", "key": "105315000", "hours": 24,
  "condition": { "min_level": 3 }, "language": "de" }
```

`kind: "weather"` takes a **DWD warncell** id and reports an official warning
coming into force at or above `min_level` (default 2).

**Four constraints to design around, all of them real:**

| constraint | consequence for a fleet product |
|---|---|
| **At most 10 watches**, 24 h each (default 3 h) | ten corridors, not thirty — rotate them, or pick the roads that matter today |
| **Session-scoped** | a watch lives in the conversation that opened it; another conversation cannot see or stop it |
| **No outbound alerting** | it reaches no inbox, no SMS, no webhook. If a dispatcher asks to be paged, the honest answer is that the service cannot do it — you page them, from your side, off the conversation |
| **Resources, not push** | `viafrei://watches` lists what is running and `viafrei://watch/{id}` is one of them; resources support `subscribe`, which is how a report arrives |

`stop_watch` ends one, by `watch_id` or by `uri` (`viafrei://watch/12`) — one of
the two, not both. A watch id from another session is reported as not found, never
silently stopped. Close watches when the shift ends; you only have ten.

### 7. Is local transport working — `check_transit_disruption`

Relevant if your drivers or warehouse staff commute, or if you run a mixed
operation:

```json
{ "region": "Nordrhein-Westfalen", "window_min": 120, "language": "de" }
```

Region-wide only, window at most 120 minutes. **These figures are CC BY-SA 4.0**
— see the attribution section.

## Putting the briefing together

A shape that works:

1. **Batch** the corridors five at a time into `check_autobahn_traffic`; page on
   `_meta.nextCursor`.
2. **Loop** `check_road_status` once per road, `horizon_days: 3`.
3. **Loop** `find_roadworks_ahead` once per road for the week's window.
4. **Loop** `check_weather_warnings` once per depot, `min_level: 2`.
5. **Open watches** on what is restricted — at most ten, `event: "reopen"`.
6. **Carry every attribution line into the briefing document**, grouped at the
   end. Not a link to this page: the lines the server sent, with their URIs.
7. **State the age of the picture.** The motorway feed is ~5 min old; say so.

Serialise the calls rather than firing everything at once. The service is free
while it stabilises and asks for fair use; a briefing that runs once at 05:30 is
fair use, and a briefing that loops every thirty seconds is not.

## Attribution — what you owe

A briefing is a **document**, and that changes the calculus: it is stored, it is
circulated, and it outlives the conversation. Everything the licences ask of a
chat answer, they ask of the briefing — more visibly.

- **Every attribution line the results carried goes into the briefing.** Not
  once per fleet, once per source that answered. Reproduce the lines **the server
  sent**: the real ones name each source's URI, and CC BY 4.0 § 3(a)(1)(A)(iv)
  makes you keep it. CC BY 4.0 § 3 terminates the grant when the condition is not
  met — this is not a formatting preference.
- **When a result carries `_meta.purposeNote`, reproduce that sentence verbatim**
  in the briefing. It is a legal condition of the data.
- On this page you will see, among others: `Verkehrsdaten: Autobahn GmbH des
  Bundes`, `Arbeitsstellen: Bundesanstalt für Straßen- und Verkehrswesen (BASt)
  via Mobilithek, CC BY 4.0, bearbeitet`, the GeoNutzV line for lorry parking
  (`LKW-Parken: © Lkw-Parken BAB Deutschland / Bundesministerium für Verkehr
  (BMV) … — GeoNutzV, Daten verändert`), and the DWD's prescribed `Quelle:
  Deutscher Wetterdienst`.
- **The DWD line is fixed by law** (§ 7 DWD-Gesetz): three words, not to be
  reworded, translated or abbreviated, and it must sit next to the DWD information
  it belongs to. Where the answer is ViaFrei's *summary* rather than the DWD's own
  words, it carries `Datenbasis: Deutscher Wetterdienst, zusammengefasst` instead
  — one or the other, never both, because an altered warning must not look
  official. If your briefing rewrites a warning further, the same rule applies to
  you.
- **Autobahn GmbH publishes openly but publishes no reuse licence text.** ViaFrei
  names the source on every answer and treats redistribution beyond showing the
  answer as an open question with the publisher. A briefing circulated inside the
  company is a long way from republishing; if you intend to publish it outside,
  ask them.
- **`check_transit_disruption` figures are DELFI, CC BY-SA 4.0.** Share-alike
  travels: anything you derive from them — a punctuality number on a dashboard, a
  table of delays — has to be offered under CC BY-SA 4.0, and it may **not** be
  blended into a work you publish under a different licence. Keep it in its own
  section with its own line, or leave it out.

## Fuel: read this before you write a line of code

**This is the section most likely to turn a good product into a licence breach,
and the breach is not hypothetical — misuse costs the licence to receive the data
at all, ours and yours.**

Fuel prices come from **MTS-K**, the Markttransparenzstelle für Kraftstoffe at
the Bundeskartellamt, through Tankerkönig. German competition law (**§ 47k GWB**)
lets a consumer-information service receive them **for one purpose only: telling
consumers what fuel costs right now.**

### What that means, in plain words

- **Show the price to the person who asked. Do not redistribute it.** Not the raw
  price, not a table, not a comparison, not an average, not a chart, not a
  "derived" dataset. The Bundeskartellamt's guidance says **the form makes no
  difference** — real-time or old, raw, reformatted or aggregated — and names
  analyses built from the data as caught too. Tankerkönig's own terms forbid
  passing the data on outright.
- **Never let it reach the fuel industry.** Not mineral-oil companies, station
  operators, their trade bodies, and not the IT providers working for them — price
  reporters, till-system and fuel-card vendors, station IT. **If your recipient
  might pass it on to that sector, you may not supply them either.**
- **The publisher enforces it technically as well.** Its terms state that attempts
  to pull the data in bulk are blocked and the key deactivated. MTS-K also sets a
  **minimum interval per station**, and needless querying is a real risk to the
  access itself.

### What that rules out, concretely

Every one of these is a normal, sensible fleet feature, and every one of them is
out:

| tempting | verdict |
|---|---|
| Put today's cheapest diesel per corridor in the morning briefing that gets filed and circulated | **No.** A stored, circulated document is redistribution, whatever it is called internally. |
| Keep the prices you fetched so tomorrow's briefing can show a trend | **No.** Building a dataset out of it is exactly what the purpose limit forbids, and there is no price history to fetch anyway. |
| Average the prices along the A3 to set a fuel budget | **No.** An aggregate is caught; the form makes no difference. |
| A price-comparison screen, a chart, a "cheapest brand" league table | **No.** |
| Sweep every station near every depot nightly to have the data ready | **No.** Bulk collection is blocked by the publisher and forbidden by the terms; it also burns the per-station interval. |
| A driver asks the assistant where to fill up now, and the assistant answers with the stations, prices and the purpose note | **Yes.** That is the licensed purpose. |

### So how do you build the fleet feature?

Design it as an **answer to a person about to buy fuel**, not as data in a
pipeline:

1. The driver (or the dispatcher, on that driver's behalf, for that stop) asks.
2. You call `find_cheapest_fuel` **then**, for **that** place:
   ```json
   { "place": "Köln", "fuel": "diesel", "radius_km": 10, "limit": 5, "language": "de" }
   ```
   Radius is capped at 25 km and the list at 10 stations by the provider's terms.
   The result names the age of any price over an hour old.
3. You show the answer, the **attribution line**
   (`Tankstellenpreise: Tankerkönig.de — MTS-K, CC BY 4.0, bearbeitet`, with the
   publisher link, which for this source is part of the obligation) and the
   `_meta.purposeNote` **sentence verbatim**.
4. You do **not** store it, aggregate it, file it in the briefing document, or
   put it on a dashboard anyone else reads.

Also worth knowing: **fuel coverage is not nationwide.** ViaFrei watches a limited
set of stations on the publisher's terms and asks for a station's details only when
somebody actually asks a question. Outside that set you may get nothing back —
that is a consequence of the MTS-K rules, not a hidden gap. And the historical
price archive published beside the API is **CC BY-NC-SA** (non-commercial); it is
not a source for any answer here and will not be while that licence stands.

**If you are not certain your product is a consumer-information service under
§ 47k GWB**, that is a question for the publisher and the Bundeskartellamt, not
one this page can answer for you. The full statement is in
[`SOURCES.md`](https://github.com/mavrovde/viafrei-mcp/blob/main/SOURCES.md),
and a report about data being redistributed where it should not be is welcome
through the private channel in
[`SECURITY.md`](https://github.com/mavrovde/viafrei-mcp/blob/main/SECURITY.md)
— it is treated as a licence report, not a bug.

Everything else you fetch is fine to put in the briefing, with its line attached.
Fuel is the one that is not.

## Next

- **[[Use case Driving Munich to Berlin]]** — the same road tools, one driver.
- **[[FAQ]]** — limits, commercial use, what to do when a source is down.
- **[[Tools at a glance]]** — the full `watch_situation` matrix.
