# Use case: First road trip in Germany

**New country, new car, two kids in the back. The questions nobody likes to
ask out loud, answered before the first motorway on-ramp.**

*For everyday travellers.*

## Meet the Mendes family

Ana and Rui moved from Lisbon to Stuttgart in September. Rui's new job came
with a parking space and, a few weeks later, a car. Their first free weekend is
coming up, and the plan is simple: drive down to Lake Constance (der Bodensee),
show the kids the boats, come back on Sunday.

Simple, until Ana starts thinking about it on Thursday evening.

*Do we need one of those green stickers? Is it true there is no speed limit?
It's November. Do we need winter tyres? What are we supposed to carry in the
car?* Their German is still at the "Guten Morgen" stage. Reading official
websites about it is not how anyone wants to spend a Thursday night.

So Ana asks her AI assistant, which has ViaFrei connected. She asks in English
and gets English back. The German words she will see on signs, like
*Umweltzone* or *Feinstaubplakette*, are kept in brackets, so she will
recognise them on the road.

## Thursday evening: the rules

| Ana asks | the tool that answers |
|---|---|
| *Do we need an emission sticker to drive in Stuttgart?* | `get_driving_rules` with `topic: "lez"`, `city: "Stuttgart"` |
| *Is there really no speed limit on the Autobahn?* | `get_driving_rules` with `topic: "speed"` |
| *Do we need winter tyres in November?* | `get_driving_rules` with `topic: "winter"` |
| *What has to be in the car by law?* | `get_driving_rules` with `topic: "equipment"` |
| *What is the alcohol limit? Rui has a glass of wine at lunch.* | `get_driving_rules` with `topic: "alcohol"` |
| *Do we pay a motorway toll for a car?* | `get_driving_rules` with `topic: "toll"` |

The first answer is the one that matters most. **Stuttgart has a low-emission
zone covering the whole city area**, and it starts at the city boundary, not in
the centre. The answer says the car needs the **green** Feinstaubplakette. It
also says something Ana would never have guessed: a sticker from another
country, like a French Crit'Air badge, is not valid in Germany. Only the German
one counts.

The other answers are just as plain. The Autobahn has an *advisory* speed of
130 km/h, and many stretches carry signed limits. Cars pay no motorway toll.
Winter tyres and the alcohol limit each get their own short, sourced answer.

Every rule comes with **its source and the date it was last checked**. Where
something could not be confirmed, the answer says so instead of guessing. The
rules are information, not legal advice, and the answer says that too.

**Shortcut:** many assistants show a menu of ready-made prompts. The one called
`prepare_car_trip` collects all of this in one go. Give it
`destination_city: "Stuttgart"` and it gathers the sticker, the speed rules,
winter tyres, alcohol, tolls and equipment for a driver who is new here.

## Saturday morning: the road

The car is packed. Before they leave, Ana asks two more things:

| Ana asks | the tool that answers |
|---|---|
| *Is the A81 clear right now?* | `check_autobahn_traffic` with `roads: ["A81"]` |
| *Any weather warnings for Konstanz?* | `check_weather_warnings` with `place: "Konstanz"` |

The traffic answer lists what is reported on the A81 this minute: jams, slow
traffic, roadworks, closures, each with its delay. It is about five minutes
old, and it says so.

The weather answer gives the **official warnings from the DWD**, the German
weather service. If a warning is in force, Ana sees its level (1 to 4), the
area, when it starts and ends, and the official text exactly as published. If
there is nothing, the answer says so. If the data is not current, it says
*that* instead of pretending everything is fine.

## On the way: the small stuff

Somewhere near Singen the kids need a break. Ana asks:

> *What's around Singen? We need a toilet stop and maybe fuel.*

`find_nearby` with `place: "Singen (Hohentwiel)"` gives a quick overview: the
nearest filling stations, charging, parking, the railway station and the
motorway junction, each with its distance. It is a quick look, not an
encyclopedia. It does not list cafés or toilets, but a filling station usually
has both.

And the question everyone hopes not to need:

> *Was machen wir bei einer Panne?* (What do we do if we break down?)

`get_driving_rules` with `topic: "emergency"` explains it: 112 for an
ambulance or the fire brigade, 110 for the police, how to form the rescue lane
(*Rettungsgasse*) in a jam, what to do in a breakdown and after a crash.
Ana reads it once on the sofa on Thursday. That is the best time to read it.

## What the family gets

- **Confidence before the trip.** The sticker, the speed, the tyres, the kit,
  all answered in their own language.
- **The rules with their sources.** Each answer is dated and says where it comes
  from, so Ana can check it herself.
- **A live look at the road and the weather** right before they leave.
- **No new app to install.** It works inside the assistant they already use.

## Good to know

- **Warnings, not forecasts.** ViaFrei gives official DWD weather warnings. It
  does not say whether Saturday will be sunny.
- **Traffic covers motorways and federal roads everywhere, and city streets and
  Landesstraßen where the city or Land publishes its own feed (Berlin, Hamburg
  and Köln among them; `viafrei://coverage` lists them all).** Elsewhere a city means its urban motorways.
- **The rules are curated and dated, not legal advice.** For a fine or a court
  case, the official text is what counts.
- **Answers come in German or English.** Place names and road numbers are never
  translated.
- **No route planning.** ViaFrei does not say how to get from Stuttgart to
  Konstanz. Their navigation app does that. ViaFrei tells them what is
  happening on the roads they name.
- **The sticker is bought elsewhere.** ViaFrei tells you which plaque a city
  needs. You buy it from an official issuer. The resource
  `viafrei://rules/low-emission-zones` says where.
- **Every answer ends with a source line.** It is part of the answer, and a good
  app shows it.

## Try it

Add ViaFrei to your assistant. One address, no key, no sign-up:

```
https://mcp.viafrei.de/mcp
```

How to add it in your app: **[[Connecting your assistant]]**. Then ask:
*"Do I need an emission sticker for Munich?"*

## Next

- **[[Use case An EV on a long weekend]]** — the same kind of trip in an
  electric car.
- **[[Use case Driving Munich to Berlin]]** — briefing a long motorway drive.
- **[[FAQ]]** — free, languages, what happens when a source is down.
