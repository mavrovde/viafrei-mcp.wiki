# Use case: Driving Munich to Berlin

**Six hundred kilometres, one motorway, and four tool calls that turn "should I
leave now?" into an answer with sources on it.**

## The situation

It is a Tuesday morning. Someone is driving from Munich to Berlin — out on the
A99, up the A9 the whole way, onto the A10 Berliner Ring at the far end. They
want to know three separate things that people usually mash into one question:

1. What is happening on those roads **this minute**?
2. Is the A9 actually **open** — including a closure announced for tonight?
3. Will they hit **planned roadworks** on the way, and do they need to stop for
   fuel or a charge?

Those are three different feeds with three different time horizons, which is why
they are three different tools.

## What you ask

> Ich fahre heute München → Berlin über die A9. Wie sieht's aus?

or

> Brief my drive from Munich to Berlin today — A99, A9, A10. Fuel stop somewhere
> around Nuremberg, and where do I park in Berlin?

There is also a prompt for exactly this: **`plan_departure`** with
`origin: "München"`, `destination: "Berlin"`, `roads: "A99, A9, A10"`. It runs
the weather-warning, road-status and live-traffic calls itself and ends in one
go/no-go sentence. Leave `roads` out and the recipe names the obvious ones and
says that it did.

## Which tools answer it, and why

### 1. The whole route in one call — `check_autobahn_traffic`

```json
{
  "roads": ["A99", "A9", "A10"],
  "kinds": ["warning", "closure", "roadworks"],
  "limit": 20,
  "language": "de"
}
```

This is the tool's whole point: **up to five motorways per call**, results
grouped per road in the order you list them. Name every motorway the route uses
and the drive is briefed once rather than three times. `"A9"`, `"A 9"` and
`"a9"` are the same road.

It answers about **now** — jams, slow traffic, hazards, full closures and
construction sites in force this minute, with delay and speed. The data is
**~5 min old**, which the tool says itself.

Narrow `kinds` only when the *subject* of the question is one of those
categories by name. For a general briefing, leave all three in.

### 2. Is the road open, tonight and tomorrow — `check_road_status`

```json
{ "road": "A9", "horizon_days": 1, "language": "de" }
```

`check_autobahn_traffic` answers "what is reported right now". It does **not**
answer "is the A9 open" for a closure with no time word, or one announced for
tonight or the weekend. That is this tool, one road per call, up to 14 days
ahead. Closures come first, then restrictions in force, then planned works.

Set `horizon_days` to what was actually asked: `0` for *right now / gerade /
jetzt*, `1` for *tonight*, `3` (the default) for *this drive*.

### 3. Roadworks on a date — `find_roadworks_ahead`

```json
{ "road": "A9", "from": "2026-09-29", "to": "2026-10-03", "language": "de" }
```

One road per call, Bundesautobahnen only, window at most 90 days. Use it when a
date is named, when the question says *geplant*, or when someone asks how long a
site will last. It returns the section and direction as published, what is
restricted, and the start and end. Resolve *"next Friday"* into a real date
yourself — this argument takes `YYYY-MM-DD`, not words.

For a multi-motorway route you call it once per road. Do not reach for it when
somebody said "Baustellen" with no date and no *geplant* — that is
`check_autobahn_traffic`.

### 4. The stop — `find_cheapest_fuel` or `find_charging_station`

Both accept a motorway as `place`, so "somewhere around Nuremberg on the A9"
works two ways:

```json
{ "place": "Nürnberg", "fuel": "diesel", "radius_km": 10, "limit": 5, "language": "de" }
```

```json
{ "place": "A9", "connector": "ccs2", "min_power_kw": 150, "radius_km": 25, "language": "de" }
```

Pass the grade the person named — a diesel driver is not helped by a petrol
price. The fuel radius is capped at 25 km and at 10 stations by the provider's
own terms; a wider circle is a dataset request, not a consumer question. The
result names the age of any price over an hour old.

A charging stop is worth a detour, so `find_charging_station` defaults to a wider
10 km and also caps at 25. `only_available: true` restricts the answer to sites
with a point reported free — but **live availability exists only for the
operators who publish it**, so most sites come back as *unknown status*, never as
free.

If they also want somewhere to rest, `find_parking` takes a road directly:

```json
{ "road": "A9", "kind": "truck", "limit": 5, "language": "de" }
```

### 5. The far end

Two calls worth making before arrival:

```json
{ "place": "Berlin", "min_level": 2, "language": "de" }
```

`check_weather_warnings` gives the official DWD warnings in force, with the
DWD's own Warnstufe 1–4 and the official text unaltered. `min_level: 2` skips
the routine ones. It says so when the data is not current, rather than reporting
an all-clear it cannot stand behind.

```json
{ "place": "Berlin", "radius_km": 10, "limit": 5, "language": "de" }
```

**Be honest with your users about what `find_parking` returns today.** The
licence for station car parks is read and the loader exists, but nothing on the
public service answers with a town `car_park` as of 2026-09-27 — what comes back
is motorway lorry parking and unclassified sites. A facility that publishes no
occupancy is reported as *no count published*, never as zero free spaces. If
your product promises "a Parkhaus in Berlin-Mitte", that promise is ahead of the
data. The `plan_arrival_parking` prompt exists and works; it simply reflects the
same coverage.

## What you get back

Structured results plus a readable summary, with times in **Europe/Berlin** and
the answer in the language of the question. Per road: the events, with delay and
speed where the feed carries them. Per station or charge point: brand or
operator, address, distance, price where published, open state or availability.
Per roadworks site: section, direction, restriction, start, end.

Long lists paginate. `check_autobahn_traffic` returns a
`_meta.nextCursor` you pass back as `cursor` for the next page.

`find_roadworks_ahead` returns every site it found in the structured half while
the readable text prints the first ten and says how many more there are — so a
short summary never hides a site from an agent reading the JSON.

## Attribution — what you owe

Every one of these results carries an **attribution line**, and it has to reach
the person reading the answer. Reproduce the line **the server sent you**, not a
copy from a page: the real one names each source's URI, and CC BY 4.0
§ 3(a)(1)(A)(iv) makes you keep a URI the licensor supplied.

On this route you will see lines from several publishers at once — Autobahn GmbH
for the live motorway picture, BASt for planned roadworks, Lkw-Parken/BMV under
GeoNutzV for lorry parking, DWD for the warnings, Tankerkönig/MTS-K for fuel.
Several end in `bearbeitet` ("edited") because an answer is always a derived
form, and CC BY 4.0 § 3(a)(1)(B) makes you say so.

Two specifics for this page:

- **`Quelle: Deutscher Wetterdienst`** is prescribed by law (§ 7 DWD-Gesetz) and
  may not be reworded, translated or abbreviated, and it must sit next to the DWD
  information it belongs to. Where the answer shows a *summary* instead of the
  DWD's own words it carries `Datenbasis: Deutscher Wetterdienst, zusammengefasst`
  instead — one line or the other, never both, because an altered warning must not
  look official.
- **The fuel result carries a purpose note in `_meta.purposeNote`.** Show that
  sentence **verbatim**. MTS-K prices are consumer information only: show the
  price to the driver who asked, and do not redistribute it in any form. See
  **[[Use case Fleet and logistics briefings]]** for where that bites hardest.

If a `place` you passed was resolved from OpenStreetMap rather than from the
server's own gazetteer, the result also carries
`OSM-Standortdaten: © OpenStreetMap-Mitwirkende, ODbL 1.0` and names `osm` in
`_meta.sources`. Do not infer this from the shape of your question — **read
`_meta.sources` on the answer you actually got.**

The full register:
[`SOURCES.md`](https://github.com/mavrovde/viafrei-bridge/blob/main/SOURCES.md),
or the live resource `viafrei://attribution`.

## Next

- **[[Use case An EV on a long weekend]]** — the same drive with a battery.
- **[[Use case Fleet and logistics briefings]]** — the same calls, every morning,
  for twelve drivers.
- **[[Tools at a glance]]** — every parameter.
