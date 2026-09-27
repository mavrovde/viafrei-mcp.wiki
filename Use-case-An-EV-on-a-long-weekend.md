# Use case: An EV on a long weekend

**CCS at 150 kW, a Feinstaubplakette for the city at the far end, and a coffee
within walking distance of the charger.**

## The situation

Friday afternoon. A rented electric car, a three-day weekend, and a driver who is
not German and has never heard of an Umweltzone. They need three things that
have nothing to do with each other:

1. A charger that fits their car and is fast enough to be worth stopping for.
2. Permission to drive into the city they are going to — the low-emission-zone
   badge is a **city** rule, not a national one, and an E-Kennzeichen's
   privileges differ per city.
3. Something to do for the forty minutes the car is plugged in.

## What you ask

> Wo kann ich zwischen Leipzig und Dresden mit CCS und mindestens 150 kW laden?

> I'm driving a rental EV into Stuttgart on Saturday. Do I need a sticker?

> What's within walking distance of that charger?

The matching prompts: **`plan_fuel_stop`** with `energy: "electric"` (it switches
the recipe from fuel grades to charging points and takes `break_too` if they also
want somewhere to rest), and **`prepare_car_trip`** with
`destination_city: "Stuttgart"` and `vehicle: "electric"`, which adds the
charging and badge rules on top of the general duties.

## Which tools answer it, and why

### 1. A charger that fits — `find_charging_station`

```json
{
  "place": "Leipzig",
  "connector": "ccs2",
  "min_power_kw": 150,
  "radius_km": 25,
  "limit": 10,
  "language": "en"
}
```

The two filters that matter:

| `connector` | what it is |
|---|---|
| `ccs2` | CCS Combo 2 — the DC fast-charging standard on almost every European EV |
| `type2` | Typ 2 / Mennekes — the AC socket |
| `chademo` | older Japanese DC, e.g. a Nissan Leaf |

Omit `connector` unless the person named a plug. Then `min_power_kw` (1–1000)
turns "fast charging" into a number: **50** = DC fast, **150** = HPC, **300** =
the fastest posts in Germany. Omit it for a plain "where can I charge" — 11 kW
overnight is a real answer to that question and filtering it out is unhelpful.

`radius_km` defaults to 10 here, wider than the fuel radius, because a charging
stop is worth a detour. It is capped at 25 km and at 10 sites; a larger circle is
a dataset request rather than a driver's question.

You get back: operator, connector types, maximum power, price per kWh where
published, and how many points are free right now **where the operator publishes
live status**.

#### Be honest about availability

This is the one thing to get right in your product copy. **Live availability does
not exist for most of Germany** — only some operators publish it. A site with no
status feed is reported as `keine Statusdaten`, and the result closes with a
sentence saying that this means **unknown, not free**. Do not render unknown as
available.

`only_available: true` returns only sites with at least one point reported free
right now. Use it when the person asks what is free at this moment — and expect a
short list, because it can only ever contain the operators who publish status.

If they want to be told when a post frees up rather than refreshing:

```json
{ "kind": "charger", "key": "<site id from find_charging_station>",
  "hours": 1.5, "language": "en" }
```

`kind: "charger"` reports **a point turning free**; `condition.point_id` narrows
it to one specific post instead of any of them. The watch lives in this
conversation only — no e-mail, no SMS — for up to 24 hours.

### 2. Permission to be there — `get_driving_rules`

```json
{ "topic": "lez", "city": "Stuttgart", "language": "en" }
```

```json
{ "topic": "ev", "city": "Stuttgart", "language": "en" }
```

Nine topics: `lez` (low-emission zone and the Feinstaubplakette), `speed`
(including the Autobahn advisory 130), `winter` (the winter-tyre duty), `alcohol`,
`toll` (car and lorry), `truck_ban` (the Sunday lorry ban), `equipment` (what must
be in the car), `emergency` (112, 110, the Rettungsgasse) and `ev`.

**`city` matters for exactly two of them.** It narrows `lez` to that city's zone,
and it adds the per-city caveat to `ev` — because the E-Kennzeichen's
privileges (free parking, bus lanes) are decided locally and differ from town to
town. Everything else is nationwide, and you leave `city` out.

`topic: "ev"` covers what an electric car needs in Germany: the E-Kennzeichen and
why its privileges vary, the green plaque, the **right to ad-hoc card payment** at
a public charge point, plug standards, how prices have to be shown, and what to do
in an emergency.

The answers are curated, sourced and **dated**, reviewed at least twice a year.
They carry a review date, and they are **informational, not legal advice** — say
so where your product says anything else.

Three resources go deeper than the tool, and a client can read them directly:

- `viafrei://rules/driving-in-germany` — all of it, German and English in one
  document.
- `viafrei://rules/low-emission-zones` — which cities run a zone, which plaque
  they require, and where to buy it. **Düsseldorf is named but excluded**: its
  zone data is under a closed licence, and the resource says so rather than
  guessing.
- `viafrei://rules/electric-driving` — the EV document in full.

### 3. Forty minutes to kill — `describe_location` and `find_nearby`

A charging result gives you a coordinate. Turn it into words — the numbers below
are only there to show the shape of the call, not a real site:

```json
{ "lat": 51.3397, "lon": 12.3731, "language": "en" }
```

`describe_location` returns the nearest address, settlement, Kreis,
administrative area and motorway junction, **each with its own distance** — enough
to say "you are at the edge of an industrial estate, 1.2 km from the town centre"
rather than reciting coordinates at a driver.

One caveat the tool states itself: those gazetteer facts are the **nearest point,
not a boundary lookup**. Near a border it can differ, and the administrative point
can be a Regierungsbezirk rather than a Land. Do not build a jurisdiction check
on it.

Then, what is actually around:

```json
{ "lat": 51.3397, "lon": 12.3731, "radius_km": 2,
  "categories": ["parking", "station"], "language": "en" }
```

`find_nearby` is the one-glance tool: fuel, charging, parking, the nearest railway
station and the nearest motorway junction, each with its distance. Radius 1–15 km
(default 5), up to 3 per category. Omit `categories` for all five — the full
picture is usually the useful answer.

It is deliberately **not** a search tool. For a named thing — a café by name, a
supermarket chain — use `find_poi`:

```json
{ "name": "Rewe", "in": "Leipzig", "category": "shop", "limit": 5, "language": "en" }
```

Give `in` (a town) when you can: far faster and far less ambiguous than a
nationwide search. See **[[Use case Building a local guide agent]]**.

### 4. Worth one more call

```json
{ "place": "Dresden", "min_level": 2, "language": "en" }
```

`check_weather_warnings` — an ice warning changes an EV weekend more than it
changes a petrol one, because cold costs range.

## What you get back

Charging sites nearest first, with operator, plugs, kW, price per kWh where
published, and availability or an explicit "no status published". Rules as prose
with a review date. A coordinate turned into a sentence with distances. All times
Europe/Berlin, all answers in the language of the question.

## Attribution — what you owe

Charging data reaches the service through the national access point under the EU
alternative-fuels rules (AFIR), and **the licences are not uniform**. You will see
lines like:

```
Ladepunkte: Eco-Movement via Mobilithek, CC BY 4.0, bearbeitet
Ladepunkte: EnBW AG via Mobilithek, CC BY 4.0, bearbeitet
Ladepunkt-Verfügbarkeit: Tesla Germany GmbH via Mobilithek, CC0 1.0
Ladepunkt-Verfügbarkeit: Volkswagen Group Charging GmbH via Mobilithek, CC0 1.0
```

The pattern so far is that **static** master data is CC BY 4.0 and **dynamic**
availability is CC0 1.0 — but that is a pattern, not a rule, and it has been wrong
before, so read the line on the answer rather than assuming. CC0 attaches no
condition at all; the service names those publishers anyway because an answer
should say where it came from, and CC0 does not waive trade marks.

**Whatever the licence, show the attribution line the result carries**, and when
a result carries `_meta.purposeNote`, reproduce that sentence verbatim. It is a
legal condition of the data, not a caption.

The driving rules are ViaFrei's own compiled text, and the answer carries its
attribution and its review date. Show both.

`describe_location`, `find_poi` and any `place` the gazetteer could not resolve
come back OpenStreetMap-derived, under **ODbL 1.0**:

```
OSM-Standortdaten: © OpenStreetMap-Mitwirkende, ODbL 1.0
```

The test is **which table answered**, not which tool you called — read
`_meta.sources`. If you build your own database out of those results and use it
publicly, you owe your recipients the same offer ViaFrei makes under ODbL § 4.6;
`viafrei://attribution` states it, and an issue on the repository reaches the
maintainers.

Full register:
[`SOURCES.md`](https://github.com/mavrovde/viafrei-bridge/blob/main/SOURCES.md).

## Next

- **[[Use case Building a local guide agent]]** — the place tools in depth, and
  the ODbL.
- **[[Use case Driving Munich to Berlin]]** — the motorway side of the same trip.
- **[[Tools at a glance]]** — every parameter, plus the rules resources.
