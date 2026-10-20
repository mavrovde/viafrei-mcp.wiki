# Use case: Getting thousands to an event

**A festival, a trade fair, a home match. How organisers and venues can use
ViaFrei for travel planning in the weeks before, travel questions on the day,
and the trip home, with honest limits on each.**

*For businesses.*

## At a glance

| | |
|---|---|
| **Who it is for** | Event organisers, venues and arenas, trade-fair teams, sports clubs, conference planners |
| **What it does** | Gives your planning team, your visitor chat or your on-site info desk live, sourced answers about motorways, planned roadworks, closures, train departures at railway stations, regional bus-and-train punctuality, station lifts, weather warnings, parking and charging |
| **Three moments** | Weeks before (planning) · the day itself (arrival) · the evening (getting home) |
| **What it costs today** | Nothing. No key, no account, free while the service stabilises |

## The scenario

A two-day open-air festival outside a mid-sized town, 15,000 visitors a day.
Half come by car, half by train and shuttle bus. The organising team is six
people, and in the final week every one of them becomes a travel help desk.

ViaFrei does not replace the traffic plan, the police briefing or the
shuttle-bus contract. It takes care of the many small, factual questions around
them, quickly and with the source named.

## Moment 1: weeks before (planning)

| the team asks | the tool that answers |
|---|---|
| *What roadworks are planned on the A7 on the festival weekend?* | `find_roadworks_ahead` with `road: "A7"`, `from` and `to` set to the weekend's dates |
| *Are there any planned closures on the A7 in the next two weeks?* | `check_road_status` with `road: "A7"`, `horizon_days: 14` |
| *Where is lorry parking along the A7 for our suppliers?* | `find_parking` with `road: "A7"`, `kind: "truck"` |
| *Is the Sunday lorry ban relevant for our build-up crews?* | `get_driving_rules` with `topic: "truck_ban"` |
| *Which charging sites are within 10 km of the venue?* | `find_charging_station` with `place` (the venue's address), `radius_km: 10` |

**Why it helps:** planned roadworks are published per motorway section with
start and end dates. A lane closure on your main access road during your event
weekend is something you want to know three weeks ahead, not on the morning.
`find_roadworks_ahead` takes a date window of up to 90 days, one motorway at a time.

## Moment 2: the day itself (arrival)

| a visitor (or your desk) asks | the tool that answers |
|---|---|
| *Is there a jam on the A7 or the A4 right now?* | `check_autobahn_traffic` with `roads: ["A7", "A4"]` |
| *Is the A7 closed anywhere right now?* | `check_road_status` with `road: "A7"`, `horizon_days: 0` |
| *Are there any storm warnings for the festival site?* | `check_weather_warnings` with `place` (the town or the site's address) |
| *Are buses and trains in the region running normally?* | `check_transit_disruption` with `region` (the town or its Kreis) |
| *Does the lift at the station work? I use a wheelchair.* | `check_station_facilities` with `station` |
| *Where can I park and ride?* | `find_parking` with `place`, `kind: "park_and_ride"` |

**For the operations team:** open a watch instead of refreshing a web page.
*"Tell me if a DWD warning of level 3 or higher comes into force for the site"*
becomes `watch_situation` with `kind: "weather"`, the warncell that
`check_weather_warnings` returned, and `condition: {"min_level": 3}`. *"Tell me
if a restriction appears within 10 km of the site"* is `kind: "place"` with
`condition: {"radius_km": 10}`. The watches report into the assistant
conversation that opened them, for up to 24 hours.

## Moment 3: the evening (getting home)

| a visitor asks | the tool that answers |
|---|---|
| *It's 22:00. Which trains leave the station in the next hour?* | `get_train_departures` with `station`, `duration_min: 60` (live delays, up to 2 hours ahead) |
| *Is the A4 clear for the drive home?* | `check_autobahn_traffic` with `roads: ["A4"]` |
| *Diesel, still open at 23:30 near the site?* | `find_fuel_station` with `place`, `fuel: "diesel"`, `open_at: "23:30"` |

## What you get

- **Fewer surprises.** Planned roadworks and closures on your access roads,
  weeks in advance.
- **A help desk that scales.** The same question asked a thousand times gets the
  same sourced answer a thousand times.
- **Accessible arrival information.** Live lift and escalator status at railway
  stations, with "unknown" kept separate from "working".
- **A calmer control room.** Watches report changes in the conversation instead
  of someone refreshing a traffic map.
- **Two languages.** German and English, answered in the language of the
  question.

## What it is, and what it isn't

**It is** live, sourced travel information from official German open data,
reachable from any MCP-capable assistant through one URL.

**It isn't:**

- **A traffic-management or crowd-control system.** It does not replace your
  traffic plan, the police or your shuttle operator.
- **A journey planner.** It shows departures and road states. It does not route
  15,000 people.
- **A source for event diversions.** Traffic covers motorways and federal roads everywhere, and city streets and
  Landesstraßen where the city or Land publishes its own feed (Berlin, Hamburg
  and Köln among them; `viafrei://coverage` lists them all).
  A temporary closure of the road in front of your gate is in it only if the
  city publishes it there.
- **A forecast.** Official weather warnings only.
- **A broadcaster.** It sends no SMS, e-mail or push messages. Your own channels
  do that.
- **Timetables weeks ahead.** Train departures at DB stations are live, up to
  2 hours ahead (`get_train_departures`). `get_departures` gives planned times at
  any bus or tram stop, with live delays where they are held, up to 3 days ahead —
  not the festival weekend three weeks from now. Your shuttle timetable stays
  yours to publish.

## The rules that come with the data

1. **Show the source line** with every answer, wherever it appears.
2. **Fuel prices are for the person who asked.** A visitor may ask where to
   fill up; the answer is for them. Fuel prices are consumer information only:
   do not put them on your event page, in an arrival guide or on a screen.
3. **Punctuality figures are share-alike (CC BY-SA).** Quoting them with their
   line is fine. Building your own published statistics from them brings the
   licence along.
4. **Republishing motorway data is a separate question.** The Autobahn GmbH
   publishes its traffic data openly but publishes no reuse licence text.
   ViaFrei names the source on every answer and treats redistribution beyond
   showing the answer as an open question. If you plan to print it in an
   official arrival guide or put it on a public screen, ask the publisher.
5. **Places and addresses are OpenStreetMap data** under the ODbL, with
   attribution.

The full register: the resource `viafrei://attribution` and
[SOURCES.md](https://github.com/mavrovde/viafrei-mcp/blob/main/SOURCES.md).

## Good to know

- **Free, without guarantees.** No published price, SLA or uptime promise. For an
  event, that means: use it to support your plan, never as the single point of
  failure in it.
- **Fair use.** Questions from people are what it is for. A dashboard that polls
  every few seconds is not, and the endpoint must never be load-tested. Use
  watches instead of polling.
- **Watches have limits.** At most 10 per conversation, up to 24 hours each, and
  they live only in the conversation that opened them.
- **Live parking counts are rare.** Many sites publish their capacity only.
  "No count" means unknown, never full. Each `find_parking` list holds at most
  10 sites, and sites from share-alike sources (ODbL, CC BY-SA) come back as their own separate list with their own attribution line, so an answer is not one merged "nearest ten".

## How to start

1. **Connect an assistant** to `https://mcp.viafrei.de/mcp`. Steps per app:
   **[[Connecting your assistant]]**.
2. **Ask about your own venue,** your access motorways and your nearest station,
   six weeks out and again in the final week.
3. **For a visitor-facing chat,** hand your developer
   **[[Use case Embedding ViaFrei in a travel app]]**.
4. **Large audiences or a branded integration?** Get in touch before the event,
   not during it: [viafrei.de/en/business](https://viafrei.de/en/business), or a
   [discussion](https://github.com/mavrovde/viafrei-mcp/discussions).

## Try it

```
https://mcp.viafrei.de/mcp
```

Then ask: *"What roadworks are planned on the A9 next month?"*

## Next

- **[[Use case Hotels and tourist information desks]]** — the guest-desk view of
  the same data.
- **[[Use case Fleet and logistics briefings]]** — watches for a control room.
- **[[FAQ]]** — limits, commercial use and how to report a problem.
