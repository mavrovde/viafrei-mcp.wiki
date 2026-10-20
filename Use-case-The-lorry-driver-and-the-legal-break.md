# Use case: The lorry driver and the legal break

**Four and a half hours on the clock, a full A2, and nowhere obvious to stop.
What a long-haul driver can ask during a break, and what comes back.**

*For everyday travellers.*

## Meet Marek

Marek drives a 40-tonner for a small haulier. Tonight's run goes west on the A2
from Berlin towards the Ruhr, then north on the A1. He knows the rules better
than most: after four and a half hours behind the wheel, the break is not
optional. The question is never *whether* he stops. It is *where*.

Every driver knows that hour. The lorry bays at the big service areas fill up
early in the evening. The last thing you want is to pull in at 21:40, find no
space, and push on past your hours.

So at his last stop, engine off, Marek opens the assistant on his phone. It has
ViaFrei connected. He asks in English, because that is easier for him than
German. The answers come back in English, with the German names kept so he
recognises them on the signs.

> **Safety first.** Marek asks while he is parked, never while he is driving.
> An assistant is for planning the next stretch, not for typing at 80 km/h.

## The questions Marek asks

| Marek asks | the tool that answers | what he learns |
|---|---|---|
| *Is there a jam on the A2 or the A1 right now?* | `check_autobahn_traffic` with `roads: ["A2", "A1"]` | Jams, slow traffic, closures and roadworks in force now, per road, with the delay. About five minutes old. |
| *Is the A1 closed anywhere tonight?* | `check_road_status` with `road: "A1"`, `horizon_days: 1` | Whether the road is open, closed or restricted tonight, closures first. |
| *Find lorry parking near Bielefeld.* | `find_parking` with `place: "Bielefeld"`, `kind: "truck"`, `radius_km: 25` | Lorry parking sites nearby, how many lorry spaces each has, and a free-space count **only where the operator publishes one**. |
| *List all the lorry parking along the A1.* | `find_parking` with `road: "A1"`, `kind: "truck"` | Sites along the whole motorway, so he can pick a second and a third option. |
| *Diesel, open around the clock, near Hannover?* | `find_fuel_station` with `place: "Hannover"`, `fuel: "diesel"`, `whole_day: true` | Stations flagged as open 24/7, nearest first, each with the age of its price. |
| *Am I allowed to drive on Sunday?* | `get_driving_rules` with `topic: "truck_ban"` | The Sunday and holiday lorry ban, sourced and dated. |
| *Any storm or ice warnings for Osnabrück?* | `check_weather_warnings` with `place: "Osnabrück"` | Official DWD warnings in force there, with the DWD's own level and the official text. |
| *Tell me when the closure on the A1 is lifted.* | `watch_situation` with `kind: "road"`, `key: "A1"`, `condition: {"event": "reopen"}` | A watch in this conversation that reports when the restriction clears. |

## Twenty minutes, three answers

*The story below is illustrative. What comes back depends on the roads that
night.*

**First, the road.** Marek names both motorways in one question. The traffic
tool takes up to five roads in one call, so he gets the whole stretch in one
answer: a jam near Hannover, roadworks with one lane, and the A1 clear for now.

**Then the night.** "Is the A1 closed tonight?" is a different question from
"is there a jam now", and ViaFrei treats it that way. `check_road_status` looks
ahead, here one day, and lists closures first. That is how Marek finds out about
an overnight full closure planned near one junction *before* he is sitting in
front of the barrier.

**Then the stop.** He asks for lorry parking near Bielefeld. He gets a short
list: site names, how many lorry spaces each one has, how far away it is. Most
entries say *no occupancy published*. That does not mean full. It means the
operator does not report a live count. Marek does what every experienced driver
does: he picks a first choice and keeps two backups.

If he really only wants places reporting a free space right now, the assistant
can ask with `only_with_free_spaces`. The answer then says honestly how many
sites it dropped because they publish nothing. On German motorways, that is most
of them.

**And the "what if".** The A1 closure might clear early. Marek asks to be told,
and the assistant opens a watch. Next time he opens the conversation, the
assistant can tell him whether the road has reopened. If his app supports MCP
notifications, it can tell him on its own.

## When things go wrong

Breakdowns happen. Two things help in that moment:

- **"My GPS says 52.2799, 8.0472. Where exactly am I?"** goes to
  `describe_location`. It names the nearest address, the town, the district and
  the nearest motorway junction, each with its distance. That is the sentence
  the breakdown service needs to hear.
- **"What do I do after a breakdown on the Autobahn?"** goes to
  `get_driving_rules` with `topic: "emergency"`. It covers 112 and 110, the
  rescue lane (Rettungsgasse) and what to do in a breakdown or after a crash.

## What Marek gets

- **Fewer surprises.** Closures tonight, not only jams now.
- **A plan B for parking.** Real lorry parking sites with their capacity, and
  free spaces wherever the operator publishes them.
- **Rules in plain words.** The Sunday ban, the lorry toll, what to carry,
  without digging through official PDFs.
- **The source in every answer.** Each reply ends with a line naming where the
  data comes from. That line is part of the answer, and the app should show it.

## Good to know

- **ViaFrei does not know Marek's driving hours.** It does not read a
  tachograph and does not count his time. It helps him choose *where* to take
  the break the law requires.
- **Live free-space counts are rare.** Most lorry parking sites publish only
  their capacity. "No count" means unknown, never full.
- **Parking comes in lists of up to 10.** Each list holds at most 10 sites, and
  sites from share-alike sources (ODbL, CC BY-SA) come back as their own separate list with their own attribution line, so an answer is not one merged "nearest ten".
- **Traffic covers motorways and federal roads everywhere, and city streets and
  Landesstraßen where the city or Land publishes its own feed (Berlin, Hamburg
  and Köln among them; `viafrei://coverage` lists them all).** For a lorry, `check_road_status` with
  `vehicle: "lorry"` adds the height, weight and through-traffic limits and the
  priority routes where a city or region publishes them.
- **Fuel prices are fetched when asked.** ViaFrei asks the publisher for the
  stations around the place in question, on its terms, so the first answer for a
  new area can take a moment and a station that reports nothing may be missing. Prices are shown to the person
  who asked, for their own decision, and nothing more.
- **Watches stay in the conversation.** No SMS, no e-mail. At most 10 at a time,
  for up to 24 hours each (3 by default). A road is watched as a whole, not one
  section of it.
- **Answers come in German or English.** Marek can ask in either. Road numbers
  and place names are never translated.
- **No route planning.** ViaFrei tells him what is happening on the roads he
  names. It does not plan a route for a 40-tonner. His navigation system still
  does that job.

## Try it

Connect ViaFrei to your assistant in one line. No key, no account:

```
https://mcp.viafrei.de/mcp
```

Step-by-step for each app: **[[Connecting your assistant]]**. Then ask:
*"Find lorry parking on the A7 near Kassel."*

## Next

- **[[Use case Fleet and logistics briefings]]** — the same roads, seen from the
  dispatcher's desk.
- **[[Use case Driving Munich to Berlin]]** — a full motorway briefing, step by
  step.
- **[[Tools at a glance]]** — every tool and its limits.
