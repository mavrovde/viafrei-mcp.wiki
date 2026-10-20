# Use case: Hotels and tourist information desks

**The questions guests ask at the front desk every day, answered by an
assistant with live, sourced German travel data. In German or English, at
three in the morning too.**

*For businesses.*

## At a glance

| | |
|---|---|
| **Who it is for** | Hotels, guesthouses, serviced apartments, tourist information offices, car-rental and visitor desks |
| **What it does** | Gives your guest assistant (chat on your website, a tablet in the lobby, or your staff's own AI assistant) live answers about roads, train departures at railway stations, regional bus-and-train punctuality, station lifts, weather warnings, charging, parking and local driving rules |
| **What it costs today** | Nothing. No key, no account, free while the service stabilises |
| **Effort to start** | Add one URL to an assistant that supports MCP |

## The front desk, on a Friday

A 90-room city hotel near the main station. Between check-in and breakfast, the
front desk hears the same questions again and again:

- *"Is the motorway OK? My colleague is driving in from Frankfurt."*
- *"When is the next train to the airport?"*
- *"Does the lift at the station work? My mother uses a wheelchair."*
- *"Do I need a sticker to drive into the city with my rental car?"*
- *"Where can I charge my car overnight?"*

Each one is quick to answer if you know where to look. Each one takes a
receptionist away from the guest standing in front of them. And at 03:00, the
night porter is on their own.

## What the assistant can answer

| a guest asks | the tool that answers |
|---|---|
| *Is there a jam on the A3 or the A5 right now?* | `check_autobahn_traffic` with `roads: ["A3", "A5"]` |
| *Is the A66 closed tonight?* | `check_road_status` with `road: "A66"`, `horizon_days: 1` |
| *When does the next train leave Frankfurt (Main) Hbf for the airport?* | `get_train_departures` with `station: "Frankfurt (Main) Hbf"` (the guest reads the destinations on the board) |
| *Does the lift at Frankfurt Hbf work?* | `check_station_facilities` with `station: "Frankfurt (Main) Hbf"` |
| *When does the next train leave Hamburg Hbf?* (any DB station) | `get_train_departures` with `station: "Hamburg Hbf"` |
| *Do I need an emission sticker for Frankfurt?* | `get_driving_rules` with `topic: "lez"`, `city: "Frankfurt"` |
| *Where can I charge with CCS near the hotel?* | `find_charging_station` with `place` (the hotel's address), `connector: "ccs2"` |
| *Are there any storm warnings for tomorrow's drive to Würzburg?* | `check_weather_warnings` with `place: "Würzburg"` |

Two ready-made prompts fit a front desk well: `plan_arrival_parking` (where to
leave the car at the end of a drive) and `compare_travel_options` (car or train
for a guest's day trip).

## What you get

- **Faster answers at the desk.** Staff ask in plain words and read the answer
  back. No switching between five websites.
- **A night porter who knows the trains.** The assistant answers when nobody
  else is around.
- **Accessibility you can stand behind.** Lift and escalator status at railway
  stations, with three honest states: working, out of service, unknown.
- **Answers in German or English.** Every tool answers in the language of the
  question. Station names and road numbers are never translated.
- **The source on every answer.** Each reply names where its data comes from,
  so guests know it is official data, not hearsay.

## What it is, and what it isn't

**It is** a live information layer over official German open data: Autobahn
GmbH, Deutsche Bahn, the national public-transport data platform, the German
weather service (DWD), OpenStreetMap and others. Your assistant reads it the way
a well-informed receptionist would read a departure board.

**It isn't:**

- **A booking or ticketing system.** No tickets, no fares, no reservations.
- **A journey planner.** It gives departures from a station or stop. It does not
  plan "from the hotel to the trade fair with two changes".
- **A weather forecast.** It gives official warnings in force (storm, snow, ice,
  heat), not "will it be sunny on Saturday".
- **A timetable for next month.** `get_departures` gives planned times at any
  bus, tram or train stop, with live delays where they are held, up to 3 days
  ahead; live railway boards come from `get_train_departures`. For a trip weeks
  away, the operator's own timetable is the answer.
- **A guide to the city's car parks.** Parking answers come from the operators
  that publish data, at most 10 sites per list, with share-alike sources
  (ODbL, CC BY-SA) in a separate list. Today most of what ViaFrei holds is motorway lorry parking,
  and live free-space counts exist only where an operator publishes them. Your
  own parking information is still the best answer for your own guests.
- **A complete city-street traffic service.** Traffic covers motorways and federal roads everywhere, and city streets and
  Landesstraßen where the city or Land publishes its own feed (Berlin, Hamburg
  and Köln among them; `viafrei://coverage` lists them all).
- **A notification service.** It sends no e-mail, SMS or push messages.

## The rules that come with the data

This data is free to use, and it comes with conditions. They are simple, and
they matter:

1. **Show the source line.** Every answer ends with an attribution line naming
   its source and licence. Display it wherever the answer appears: in the chat,
   on the tablet, on a printed note.
2. **Fuel prices are for the guest who asked.** If a guest asks where to fill up
   cheaply, the assistant may tell that guest. Fuel prices are consumer
   information only under German competition law: **no price board in the
   lobby, no daily fuel newsletter, no table on your website.** When a fuel
   answer carries a purpose note, show it word for word.
3. **Addresses and places come from OpenStreetMap** under the ODbL, and say so.
   Showing a guest an address is ordinary use.
4. **Punctuality figures are share-alike** (CC BY-SA). Showing them with their
   line is fine; turning them into your own published statistics brings the
   licence with it.

The full list is published as the resource `viafrei://attribution` and in
[SOURCES.md](https://github.com/mavrovde/viafrei-mcp/blob/main/SOURCES.md).

## Good to know

- **Free today, no promises beyond that.** There is no published price, SLA or
  uptime guarantee. The service is free while it stabilises. Plan your guest
  service so that it degrades gracefully if an answer is unavailable.
- **Fair use.** A guest asking a question is exactly what it is for. A lobby
  screen that refreshes every thirty seconds is not.
- **Coverage varies by source.** Fuel prices are fetched when a guest asks, on the
  publisher's terms, so the first answer for a new area can take a moment. Charging
  availability is live only for operators who publish it; "no status" means
  unknown, never free.
- **Answers are informational.** Driving-rule answers are sourced and dated, and
  not legal advice.

## How to start

1. **Try it yourself first.** Add `https://mcp.viafrei.de/mcp` to an assistant
   that supports MCP (Claude, ChatGPT in developer mode, and others). Steps per
   app: **[[Connecting your assistant]]**.
2. **Ask your desk's ten most common questions.** See which ones it answers
   well for your location.
3. **Talk to whoever runs your guest chat.** It is a single connection for them,
   no data contracts. **[[Use case Embedding ViaFrei in a travel app]]** is the
   page to send them.
4. **Planning something bigger** (a hotel group, many properties, a branded
   assistant)? **Get in touch** before you build:
   [viafrei.de/en/business](https://viafrei.de/en/business), or start a
   [discussion](https://github.com/mavrovde/viafrei-mcp/discussions).

## Try it

```
https://mcp.viafrei.de/mcp
```

No key, no account. Then ask: *"Does the lift at Hamburg Hbf work right now?"*

## Next

- **[[Use case Getting thousands to an event]]** — the same data for venues and
  organisers.
- **[[Use case The commute that broke]]** — station lifts in detail.
- **[[FAQ]]** — free, limits, commercial use, privacy.
