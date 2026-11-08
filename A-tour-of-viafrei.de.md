# A tour of viafrei.de

**The MCP server is the product, and [viafrei.de](https://viafrei.de) is its
window.** Every card on the site is the same live data your assistant gets from
the tools, rendered for a person, with the source of every figure printed under
it. This page walks through the site with real screenshots, taken on
**20 October 2026 around 08:40 Berlin time** at server 2.2.14. The figures in them
were live at that minute and are long out of date by the time you read this.
That is the point: open the site and you get this minute's.

← [[Home]] · see also [[Tools at a glance]] and [[Connecting your assistant]]

---

## One place, everything at once

![The Hamburg place page: place bar, My day chips, and the first three cards](images/site/place-hamburg-top.jpg)

Every town in Germany has its own page (`/en/place/<key>-<name>`, or
`/de/ort/…`). The headline promise is in the subtitle: *everything ViaFrei knows
about this place right now, from open data, with the source of every figure.*

Three things are worth noticing before any card:

- **The place bar** ("Hamburg · chosen") says what the page is about, and how it
  knows. On the home page it can be a remembered place, your rounded position or
  an approximate place from your network address. The page always tells you which.
- **The beta notice** is on every page, in every language. When a decision
  depends on a closure, a departure or a price, check it with the source named.
- **"My day"** turns a page of cards into *your* page (more below).

## Three mornings

### 7:55, Hamburg: will I make the 8:10?

![Buses and trains card for Hamburg: punctuality, nearest stops, live departures](images/site/c-hamburg-stations.jpg)

The **Buses and trains** card opens with the honest number first: how many trips
in the region ran more than five minutes late in the last half hour, and how many
skipped a stop. Then come the nearest stops with what leaves in the next hour:
line, destination, minutes to go, **live delay where the operator publishes
one**, and the platform. "timetable" marks a departure with no live data, so you
know which times are promises and which are observations. Each stop also names
the nearest car park, because a commute is often half driving.

*Ask your assistant:* "What leaves next in Hamburg, and is it on time?", or
"Tell me here in this chat if the next departures in Hamburg run late". That
second one is a **watch**: the conversation is told when it changes.

### 8:20, still Hamburg: the car instead

![Roads card for Hamburg: restrictions, measured traffic state, counted traffic, city roadworks, cameras, lorry network](images/site/c-hamburg-roads.jpg)

The **Roads** card turns red ("Attention") when something in reach matters. In
Hamburg it layers what the city itself publishes:

- the **measured traffic state** (how many segments are jammed or slow right now,
  and how far away the nearest one is);
- **counted traffic**, with vehicles per quarter hour at the nearest counting
  sites, by direction;
- **the city's own roadworks** with their end dates;
- **traffic cameras** nearby, linked to the city's portal;
- for lorries, the oversize and heavy transport network and the long-lorry network,
  with the publisher's own caveats verbatim.

Note the small print: *"we do not hold federal or state roads, so for them this is
no all-clear."* A card never pretends silence is good news.

![Parking card for Hamburg: car parks with live free spaces, OpenStreetMap car parks, coach places, on-street bays](images/site/c-hamburg-parking.jpg)

**Parking** lists car parks nearest first. **Free spaces appear only where the
operator publishes them, with the time of the reading**, and where Hamburg says its
real-time figures are unverified, the card says so too. Below come the extras a
city opens up: car parks mapped in OpenStreetMap, coach places, and on-street
bays from the city's register (pay and display, loading bays, disabled-badge
bays).

![Charging card for Hamburg: three charging sites with live status](images/site/c-hamburg-charging.jpg)

**Charging** shows each site's charge points, maximum power and **live state where
the operator publishes one**, with the age of the status. *"Possibly out of date"*
is written out when a status is old, because a charger that was free two hours ago
is a guess, not a fact.

### 6:30, the A4 near Köln: a lorry driver's break

![Lorry parking card near Köln: three lorry parks with spaces and distance](images/site/c-koeln-lorry.jpg)

The **Lorry parking and rest areas** card is about the legal break: the nearest
lorry parks with their lorry spaces and distance. *"Nothing right here, the nearest
within 15 km"* is said plainly rather than leaving an empty card.

![Köln roads card with motorway badges](images/site/c-koeln-roads.jpg)

![Motorways card near Köln](images/site/c-koeln-motorways.jpg)

The **Roads** card in Köln carries the city's own restrictions: weight limits on
bridges, clearance heights at underpasses, lorry bans. The **Motorways** card has
what the Autobahn GmbH reports on the motorways in reach, with each road as its
blue badge.

### 10:00, München: a visitor with an hour to spare

![Nearby essentials in München: cash machine, pharmacy, doctor, supermarket, public toilet, police, post office](images/site/c-muenchen-pois.jpg)

**Nearby essentials** answers the questions a visitor actually has: where is a cash
machine, a pharmacy, a doctor, a supermarket, a public toilet, the police, a post
office. Each comes with its walking time and address, from OpenStreetMap, with the
licence and our free ODbL copy offer printed under it.

![Charging in München](images/site/c-muenchen-charging.jpg)

![Motorways near München](images/site/c-muenchen-motorways.jpg)

## Things to try

### Make the page yours: "My day"

![My day with Parking and Charging ticked: those cards move to the top](images/site/ux-myday.jpg)

Tick what today is about (*the morning commute, by bus and tram, at the station, on
the road, stuck in traffic, parking, charging, finding places*) and those cards
come first while the rest fold away. The choice stays in your browser, not on our
server. **Show all** brings everything back.

### Change the place, in a sentence

![The place sheet: search for Bonn, matches with Land and kind, and the privacy note](images/site/ux-place-sheet.jpg)

Tap the place bar. Type a town, a station or an address and pick from matches that
say *which* Bonn (or which of twenty Neustadts) they are. Read the lock paragraph
under it: **your place stays with you**. There is no account and no profile. A
place is remembered only when you choose it, "Forget place" deletes it at once,
and a shared position is rounded on your device to about 500 m.

### Follow one motorway end to end

![The motorway index: every motorway with its closures, jams and roadworks right now](images/site/motorway-index.jpg)

![The A7 page: length, Länder, junctions, reports now, the next planned full closure, and the stretch filter](images/site/motorway-a7.jpg)

The **motorway index** is a live board of every Autobahn: closures, jams,
warnings and roadworks per road, sortable. A motorway's own page tells its
story: from where to where, how long, through which Länder, how many junctions.
It gives **the next planned full closure** in one line, and a filter for your stretch and
direction, with parking, charging, weather and cameras as layers.

### Read the news, not just the numbers

![The News page: new features with an example question and their source, plans, and long closures](images/site/news.jpg)

**News** says what is new (each entry with a question to try and its source),
what is planned, and the long closures currently held. There is an Atom feed if you
would rather be told.

### The same page, wherever you are

| On a phone | In the dark |
|---|---|
| ![The Hamburg page on a phone](images/site/mobile-hamburg.jpg) | ![The Köln page in dark mode](images/site/dark-koeln.jpg) |

Every page works at phone width, follows your system's dark mode, and holds its
contrast in both themes. On a phone a page opens with what it is about: a motorway,
place or station page with its traffic light, its count and the first items. At
1024 px and wider (since server 2.5.17) the pages are a dashboard: the items in one
column, a map beside them that stays in view, each item linked to its mark.

### Open a station, even an underground one

Every railway station has a page with its departure board (refreshed every minute
while the tab is visible), its lifts and escalators, its platforms and the stops around
it with their own live departures. Since server 2.5.14 U-Bahn and Stadtbahn stations
have pages too, found through OpenStreetMap. "Use my location" while you stand at a
station, a fuel or charging station or a rest area opens that place's page.

### Then hand it to your assistant

![The connect page](images/site/connect.jpg)

Every card ends with **"Ask your AI assistant: …"**, a question you can paste
into an assistant connected to ViaFrei. The **connect page** shows how to add
`https://mcp.viafrei.de/mcp` to your client, with no key and no account. The
[examples page](https://viafrei.de/en/examples) shows real answers the server
gave.

## Ideas: getting more out of it

- **Before you leave:** open your destination's place page instead of your own, so
  you see parking, charging and roadworks *where you will arrive*.
- **On a trip:** open the motorway page, set your stretch and direction, and keep it
  in a tab, so the next planned full closure is one glance away.
- **For a guest or a customer:** link a place page (it has its own URL, in seven
  languages). It is a better "how to get here" than a static paragraph, because it
  is never out of date.
- **For accessibility:** a station's line in the transit card names its lifts,
  escalators and step-free platforms where the operator publishes them. Ask your
  assistant *"Is the lift at … working?"* before you go.
- **In a chat:** the "Tell me here in this chat when …" questions open a watch, so
  you stop refreshing and the conversation tells you.

## What the screenshots leave out, on purpose

- **The fuel card.** Every place page also has a fuel card with the current prices
  of the nearest stations. It is hidden in every picture here, because MTS-K fuel
  prices may reach consumers **live** and for their own decision only; a picture of
  prices on a wiki would be a copy of the data that outlives its purpose. Open the
  site to see it.
- **Your own home page.** The home page follows your location, so we do not
  publish one.
- **Anything that would date the page as fact.** Every figure above was true for a
  minute on 20 October 2026. The site is where they are true now.
