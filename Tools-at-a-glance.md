# Tools at a glance

**24 tools, 10 resources, 2 resource templates, 9 prompts — the catalogue of
server 2.6.15 (2026-11-13).** Since server 2.6.12 no tool was added or removed;
in 2.6.13 and 2.6.14 `check_transit_disruption` came to take a line,
`find_speed_cameras` to read three more cities and OpenStreetMap's fixed cameras, and
`describe_station` to take DB's own departure board at the large stations. 2.6.15
changed no tool.

The running server is the only source of truth: connect any MCP client and call
`tools/list`. This page is a readable copy of that snapshot, written for a person
rather than for a model.

Two things are true of every tool:

- **`language`** (`de` | `en`, default `de`) is accepted everywhere. Set it on
  every call to the language the person is writing in; the default is only a
  fallback. Place names, station names and road numbers are never translated, and
  in English the German term is kept in parentheses so the person recognises it on
  signs.
- **The result carries an attribution line.** Show it to whoever reads the
  answer, and when the result carries `_meta.purposeNote`, reproduce that sentence
  verbatim as well. Both are licence conditions.

Times are Europe/Berlin. Coordinates are WGS 84.

## The 24 tools

Where "Required" is blank, the tool still needs to be told *where* — pass one of
`place` or `lat`+`lon` (and, for the road tools, `road`).

| tool | what it answers | required | most useful optional |
|---|---|---|---|
| `check_autobahn_traffic` | What is happening on these motorways right now — an Ampel per road, then jams, slow traffic, closures and roadworks in force this minute, with delay and speed. Up to 5 roads in one call, or every motorway of one Bundesland with `land`. ~5 min old. | — (`roads` (1–5) or `land`) | `place` / `lat`+`lon` with `radius_km` (1–100, def 25) to put what is near a place first, `kinds` (`warning`, `closure`, `roadworks`), `limit` (1–50, def 10), `cursor` |
| `check_road_status` | Is this one road open, closed or restricted — now and over the coming days. The tool to use for "komme ich durch?" at any hour. | — (`road`, or `place` / `lat`+`lon`) | `road` (one motorway or B-road), `horizon_days` (0–14, def 3), `limit` (1–11) |
| `find_roadworks_ahead` | What roadworks are *planned* between two dates on one motorway, one Bundes- or Landesstraße in NI, BW, MV, SN or TH (in BY Bundesstraßen only), or on a city's streets by place: section, direction, restriction and start/end. One road or place per call. | — (`road` or `place`) | `from`, `to` (`YYYY-MM-DD`, window ≤ 92 days), `limit` (1–20, def 10) |
| `find_parking` | Where to stop or leave the car near a place or along a motorway, with total spaces and — where the operator publishes it — how many are free now and how old that reading is. At most 10 sites per list; share-alike sources (ODbL, CC BY-SA) come back as a separate list, not merged into one nearest-N. | — (`place`, `lat`+`lon`, or `road`) | `road`, `kind` (`rest_area`, `car_park`, `park_and_ride`, `truck`), `radius_km` (1–25, def 10), `only_with_free_spaces`, `limit` (1–10) |
| `find_charging_station` | Where an EV can charge nearby: operator, connector types, maximum power, price per kWh where published, and how many points are free right now where the operator publishes status. | — (`place` or `lat`+`lon`) | `connector` (`ccs2`, `type2`, `chademo`, or `mcs` for an electric lorry), `min_power_kw` / `max_power_kw` (1–1000), `operator`, `conditions` (`open247`, `card`, `free`, `public`; a site that states nothing is left out and counted), `radius_km` (1–25, def 10), `only_available`, `limit` (1–10, def 5) |
| `find_cheapest_fuel` | What one fuel grade costs at the cheapest stations around a place, with brand, address, distance and whether they are open. Consumer information only. | — (`place` or `lat`+`lon`) | `fuel` (`e5`, `e10`, `diesel`; def `e10`), `radius_km` (1–25, def 5), `limit` (1–10) |
| `find_fuel_station` | Which filling station: around a place under any combination of filters — grade, brand, name, open now, open at a time you name, open 24 h — sorted by distance, price or name. Every result carries the attribution and the MTS-K note, and says how old each price and opening-hours claim is. Consumer information only. | — (`place` or `lat`+`lon`) | `fuel` (`e5`, `e10`, `diesel`), `brand`, `name`, `open_now`, `open_at` (`HH:MM` or `YYYY-MM-DD HH:MM`), `whole_day`, `sort` (`distance`, `price`, `name`), `radius_km` (1–25, def 5), `limit` (1–10) |
| `find_hydrogen_station` | Where a fuel-cell car, lorry or bus can refuel: hydrogen stations nearest first, with operator, address, pumps (700 bar car, 350 bar truck/bus), opening hours where published and the record's age. No live availability or price is published. LPG and CNG are not held. | — (`place` or `lat`+`lon`) | `vehicle` (`car`, `truck`), `radius_km` (1–150, def 50), `limit` (1–10, def 5) |
| `find_speed_cameras` | Where a town publishes its speed enforcement — fixed and red-light cameras, section control, announced mobile checks and measuring sites — listed by kind and street, never by distance, with the § 23 Abs. 1c StVO notice; where no official list covers the town, the fixed cameras mapped in OpenStreetMap follow as a block of their own. For planning, not for warning while driving. | — (`place` or `lat`+`lon`) | `radius_km` (1–25, def 5; an area, not an order), `limit` (1–50, def 20, per block) |
| `find_place` | Which place a name actually refers to — every match with its kind, official key (AGS/RS), population, English name and coordinate. The tool that tells twenty Neustadts apart. | `query` | `kind` (`city`, `district`, `admin`, `station`, `stop`, `motorway`, `junction`), `near`, `lat`+`lon`, `radius_km` (1–200), `limit` (1–10) |
| `find_poi` | Where a named business or landmark is — company, shop, clinic, hotel — with its address, category and coordinate. Part of the name is enough, and brands match too. | `name` | `in` (a town — far faster than nationwide), `near`, `lat`+`lon`, `category` (`office`, `amenity`, `shop`, `tourism`, `healthcare`, `leisure`, `industrial`, `historic`, `natural`, `building`), `radius_km` (1–50, def 10), `limit` (1–25, def 10), `cursor` for the next page |
| `find_address` | The coordinate of a street address, plus what OpenStreetMap holds at that door. Needs a street and house number with a town or postcode. | `query` | `limit` (1–5, def 3) |
| `describe_location` | Where a coordinate is, in words: the nearest address, settlement, Kreis, administrative area and motorway junction, each with its own distance. | `lat`, `lon` | — |
| `find_nearby` | What is around this point in one glance — fuel, EV charging, parking, the nearest railway station and the nearest motorway junction, each with its distance. | — (`place` or `lat`+`lon`) | `radius_km` (1–15, def 5), `categories` (`fuel`, `charging`, `parking`, `station`, `junction`) |
| `find_sharing` | Where to rent a shared bike nearby: bike-sharing stations with bikes and free docks now, and free-floating bikes around, with distance and data age (nextbike networks, Donkey Republic). E-scooters are not covered. | — (`place` or `lat`+`lon`) | `radius_km` (0.1–5, def 1), `only_available` (def true), `limit` (1–20, def 8) |
| `get_driving_rules` | What the law expects of a driver in Germany: low-emission zones and the Feinstaubplakette, speed limits, winter tyres, alcohol, tolls, the Sunday lorry ban, mandatory equipment, emergencies and electric cars. Sourced and dated; not legal advice. | — | `topic` (`lez`, `speed`, `winter`, `alcohol`, `toll`, `truck_ban`, `equipment`, `emergency`, `ev`), `city` (narrows `lez`, adds the per-city caveat for `ev`) |
| `check_transit_disruption` | Whether a region's buses and trains are running normally right now: the share of trips more than 5 minutes late, trips with a cancelled stop, the trend against the previous window, and how many trips that rests on. A line ("RB33") can be named: the answer covers the districts it runs through, or asks which region when lines of that name run in several. The figures are region-wide. | — (`region`, `lat`+`lon` or `line`) | `line`, `window_min` (5–120, def 60) |
| `check_weather_warnings` | Which official DWD warnings are in force for a place — storm, snow, ice, heavy rain, thunderstorm, heat — with the DWD's own Warnstufe 1–4, the area, the validity window and the official text unaltered. | — (`place` or `lat`+`lon`) | `min_level` (0–4, def 0) |
| `get_train_departures` | What leaves this railway station next: time, line, destination, platform, delay and cancellations. An ambiguous station name comes back as a list. | — (`station` or `eva_no`) | `eva_no`, `when` (ISO-8601 with offset), `duration_min` (5–120, def 60), `limit` (1–15) |
| `get_departures` | Scheduled departures from any German public-transport stop — bus, tram, U-Bahn, S-Bahn, train, ferry — with line, destination and platform, and a live delay or cancellation per row where one is held. Also the tool for another day or a time more than two hours away. Up to 3 days ahead, 15 per call; no A-to-B journeys. | — (`stop` or `stop_id`) | `stop_id`, `when` (ISO-8601 with offset), `duration_min` (5–1440, def 60), `modes` (`rail`, `subway`, `tram`, `bus`, `ferry`), `limit` (1–15, def 10) |
| `check_station_facilities` | Whether a station's lifts and escalators are working right now — each one, where it is, its state, and the operator's own explanation. Out-of-service first. | — (`station` or `eva_no`) | `facility` (`any`, `elevator`, `escalator`), `limit` (1–50, def 20) |
| `describe_station` | One railway station as its viafrei.de page shows it: address, step-free platforms now, lifts and escalators (out of service first), platforms, the next departures with live delays, service alerts, parking and charging. | — (`station` or `eva_no`) | `eva_no`, `departures` (0–10, def 10; 0 leaves the board out) |
| `watch_situation` | Be told when something changes instead of asking again — a road reopening, a stop running late, a warning coming into force, a charge point turning free. Session-scoped. | `kind`, `key` | `hours` (0.25–24, def 3), `until` (ISO-8601), `condition` |
| `stop_watch` | End a watch this conversation opened, so no further change notifications arrive for it. | — (`watch_id` or `uri`) | — |

### `watch_situation` in detail

`kind` decides what `key` means, and which `condition` keys are allowed. A
condition key belonging to another kind is refused by name.

| `kind` | `key` | reports | `condition` |
|---|---|---|---|
| `road` | a road number — `"A8"`, `"B27"` | a closure or restriction appearing or clearing | `event`: `reopen` or `any` (def) |
| `station` | a stop DHID — `"de:14612:28"` | departures running late past the threshold | `delay_min` (1–600, def 10) |
| `region` | an AGS prefix — `"14612"` | the share of late trips crossing the threshold | `late_share` (0.01–1, def 0.25), `min_trips` (def 10) |
| `place` | the person's own words — `"Fulda"` | road restrictions appearing within the radius | `radius_km` (0.1–200, def 25) |
| `weather` | a DWD warncell — `"105315000"` | an official warning coming into force | `min_level` (0–4, def 2) |
| `charger` | a charging site id from `find_charging_station` | a point turning free | `point_id` |

At most 10 watches, 24 h each. A watch lives in the conversation that opened it:
it reaches no inbox and no phone, and a watch id from another session is not
found. If someone asks for an e-mail or SMS alert, the honest answer is that the
service cannot send one.

## The 10 resources

| URI | holds |
|---|---|
| `viafrei://attribution` | Licence and attribution text for every data source ViaFrei uses. The authoritative register — read this one before you build. |
| `viafrei://coverage` | Which feeds, places and vehicles can be answered for right now: licence, cadence and freshness per feed, plus what is deliberately not covered. |
| `viafrei://status/feeds` | Per feed, is it still arriving — green (a cycle inside the feed's own freshness window), red (stale or errored) or grey (never ran here). Subscribe to be told when a feed changes colour. |
| `viafrei://rules/driving-in-germany` | The rules a visitor needs, curated, sourced and dated: zones, speed, winter tyres, alcohol, tolls, the Sunday lorry ban, equipment, emergencies, electric driving. German and English in one document. |
| `viafrei://rules/low-emission-zones` | Which German cities run an Umweltzone, which Feinstaubplakette they require, and where to buy it. Düsseldorf is named but excluded: its zone data is under a closed licence. |
| `viafrei://rules/electric-driving` | What an electric car needs in Germany: the E-Kennzeichen and why its privileges differ per city, the green plaque, the right to ad-hoc card payment, plug standards, how prices are shown, etiquette, emergencies. |
| `viafrei://emergency` | What to dial (112, 110), how to form the Rettungsgasse, what to do in a breakdown or after a crash, and what the law requires you to carry. German and English. |
| `viafrei://watches` | The watches **this** conversation has open, with what each is watching and when it expires. Another conversation's watches are not listed and cannot be reached. |
| `viafrei://gazetteer` | What the place index holds: rows and last load per source and kind, how many carry an English name, and the sixteen Länder it can name — the coverage behind the place answers. |
| `viafrei://addresses` | What the OSM-derived address table holds per Bundesland — rows and the extract date — plus the ODbL § 4.6 offer owed to anyone who receives an address-derived result. |

Resources support `subscribe`, which is how a watch reports back and how you
learn that a feed changed colour.

## The 2 resource templates

| template | holds |
|---|---|
| `viafrei://watch/{id}` | One watch of this conversation: what is being watched, what it has reported, and the attribution of the data behind each report. Subscribe to be told when it reports something new. |
| `viafrei://place/{query}` | One place, POI or address resolved exactly the way every tool resolves `place` — a point, a short list of candidates, or an honest no — so a name can be pinned once and reused as `lat`/`lon`. |

## The 9 prompts

Prompts are ready-made recipes: they choose the tools, call them in the right
order and compose the answer. Every one takes `language` (`de` | `en`).

| prompt | what it does | arguments |
|---|---|---|
| `plan_departure` | Briefs a drive that is about to start: official weather warnings at both ends, whether each motorway is open, the jams in force this minute, ending in one go/no-go sentence. | `origin`*, `destination`*, `roads`, `departure`, `language` |
| `compare_travel_options` | Weighs one trip by car against the same trip by rail — closures and live jams on one side, next departures and the region's punctuality on the other — as two comparable paragraphs. | `origin`*, `destination`*, `when`, `roads`, `language` |
| `prepare_car_trip` | Collects what a driver must carry and know before driving in Germany and into one particular city: the zone badge, speed, winter tyres, alcohol, tolls, equipment, EV rules. | `destination_city`*, `vehicle`, `topic`, `language` |
| `plan_fuel_stop` | Finds where this traveller fills up or charges on the way: cheapest stations for one grade, or charging points with the right connector and power, plus the rest area beside them if they need a break. | `place`*, `energy`, `radius_km`, `break_too`, `language` |
| `plan_commute` | Plans one public-transport leg today: next departures with delays, platforms and cancellations, and whether the region is running normally at this hour. | `from_station`*, `to_station`, `when`, `language` |
| `plan_arrival_parking` | Finds where to leave the car at the end of a drive: the Parkhaus in town, the P+R at the edge with onward departures, or the rest area if they are early. | `destination`*, `kind`, `arrival`, `language` |
| `find_a_place` | Resolves a bare name of unknown kind — town, company, or street address — by trying each table in turn and stopping at the first that answers. The recovery move after an "ambiguous" result. | `query`*, `near`, `language` |
| `plan_local_errand` | Answers "what is around here" for one place — nearest fuel, charging, parking, station and junction in one glance — then goes deeper on one category only if asked. | `place`*, `need`, `language` |
| `explain_this_coordinate` | Turns a bare lat/lon into a sentence a traveller understands: nearest address, settlement, Kreis, administrative area and motorway junction, each with its distance. | `lat`*, `lon`*, `language` |

`*` = required.

Note that `compare_travel_options` and `plan_commute` both surface DELFI
punctuality figures, which are **CC BY-SA 4.0** and keep their own attribution;
`plan_fuel_stop` surfaces MTS-K prices, whose purpose note must be shown
verbatim.

## What the tools deliberately do not do

- **No journey planning.** There is no "how do I get from A to B" tool today. A
  departure board is not a timetable search, and `plan_commute`'s `to_station`
  only picks the right departures out of a board. See **[[Roadmap]]**.
- **No per-line realtime.** `check_transit_disruption` answers about a *region*.
  Asked about a line, it answers for the districts the line runs through, so "Is
  the S1 on time" gets that area's figures, never the line's own.
- **No weather forecast.** Official warnings only.
- **No tickets, fares or prices for travel.**
- **No price history for fuel**, and no bulk or archive access — see
  **[[FAQ]]**.
