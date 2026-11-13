# Roadmap

> **These are intentions, not commitments. There are no dates on this page, and
> nothing here is a promise.** Priorities change, a data licence can close a door,
> and a feed that looked ready can turn out not to be. What is real today is the
> catalogue on the running server — **24 tools** at version 2.6.14 — and
> **[[Tools at a glance]]** describes that. Everything below may change, slip or
> be dropped.

## Where it stands

Releases up to the 2.6 line are out. In short, what they brought:

| Line | What it added |
|---|---|
| 1.4–1.5 | protocol conformance, the OpenStreetMap address and place pipeline for all 16 Länder |
| 1.6–1.7 | the public site [viafrei.de](https://viafrei.de) with live cards, lorry parks, Niedersachsen roadworks |
| 1.8–1.9 | stabilisation, shared bikes (`find_sharing`), lift and escalator status beyond Deutsche Bahn |
| 2.0 | a site that follows your location: the cards of one place, place pages, a news page |
| 2.1 | new national feeds through Mobilithek, the motorway pages, seven site languages |
| 2.2 | cities and Länder in their own words (city traffic, roadworks and parking from their open data), lorry restrictions and priority routes, step-free stops and platforms |
| 2.3 | roadworks on Bundes- and Landesstraßen in Hessen and North Rhine-Westphalia, the motorway's short-notice works, more charging operators, MCP error codes as the specification writes them |
| 2.4 | road entries that say where, which way and when; charging by operator and power band; truck-parking occupancy; a page for every station |
| 2.5 | a whole railway station in one answer (`describe_station`), chargers for electric lorries, lifts and entrances at Berlin and Brandenburg stops, a live map on viafrei.de |
| 2.6 | a new server in Germany, reached through Cloudflare, with the same address and tools; a steadier site under load; speed-camera lists from more cities and from OpenStreetMap; punctuality asked by line |

The details of every release are in the
[CHANGELOG](https://github.com/mavrovde/viafrei-mcp/blob/main/CHANGELOG.md) and
on the [releases page](https://github.com/mavrovde/viafrei-mcp/releases). How
well the answers hold up is measured in large rounds of real questions against
production: see **[[Test rounds]]**.

## The plans written for 2.3 and 2.4

The two sections below are the plans as they were written before those lines
started, kept as written. What each release actually shipped is in the
[CHANGELOG](https://github.com/mavrovde/viafrei-mcp/blob/main/CHANGELOG.md).

## 2.3 — fix what the rounds found, more sources, more languages

### Answers that say exactly what is known

The latest checks found answers that were right in substance and wrong in what
they implied. Two examples: a parking answer that led with a park-and-ride site
33 km away while car parks stood 150 m from the centre, and a city where no
operator publishes occupancy being described as having "no free spaces". 2.3
puts these right as national rules, not per-town patches. It also brings the
findings of the latest test round, singular and plural in every language, and
clearer labels where the map data names only an operator.

### Reliability behind the scenes

One scheduler and control plane for every source, so that freshness, retries and
provider limits follow one rule everywhere. Ownership of every stored record made
explicit, so one part of the system can never retire another part's data.
Continuous monitoring with alarms. A current runtime (Node.js 24 LTS).

### More data

- **Charging:** more operators' live AFIR data (eliso, ELU Mobility, Eulektro,
  ENERANDO and Chargepool), and static-only operators shown when they are the
  nearest.
- **Roadworks:** short-duration works on motorways, and Hessen Mobil's works on
  Landes- and Bundesstraßen. Wider coverage of Bundes- and Landesstraßen in
  Nordrhein-Westfalen.
- **Public transport:** rail-replacement buses labelled as such, and fuller
  station facilities at the largest hubs.

### More languages, and easier to find

Fifteen more site languages, among them French, Spanish, Dutch, Polish, Italian,
Czech and Hungarian. ViaFrei listed in every popular MCP directory, with each
new version reaching every accepted directory automatically, and a
machine-readable server card at a well-known address on both hosts.

## 2.4 — the next round of sources

- **Parking:** occupancy from more cities (Wiesbaden, Konstanz, Würzburg,
  Amberg, Gelsenkirchen, Heidelberg, Trier) and park-and-ride occupancy in the
  Region Hannover.
- **Lorries:** lorry spaces at motorway rest areas (federal and Bavarian), and
  more private lorry parks.
- **Roads:** the Autobahn GmbH's strategic rerouting, Hamburg's traffic state
  with its forecast, Leipzig's street restrictions, and road weather and winter
  service in Nordrhein-Westfalen, Bayern and Hamburg.
- **Public transport:** departures and delays from regional journey planners
  (Baden-Württemberg, Rhein-Main), and service alerts for Köln.
- **Charging:** three more AFIR operators.
- **Operations:** backups that fit the host, kept off-site as well.

## 3.0 — ViaFrei on the home screen

Every live card of the site as a widget: Android, iPhone and iPad, macOS and the
Windows 11 widget board. Each widget shows one panel for one place, with its
sources credited as on the site, behind a small read-only interface.

## Still not on the list: "how do I get from A to B"

**The tools do not plan journeys**, and that is worth saying plainly because it
is the question people assume a transport service answers.
`get_train_departures` and `get_departures` are departure boards: what leaves
here next. `check_transit_disruption` answers for a region, never a single trip.
Nothing chains legs or changes trains. A connection and journey surface stays an
intention for a later line. When it exists it will be in the catalogue on the
server, which is the only place worth reading for what the tools are.

## What it will not become

ViaFrei is an **answer service**. You ask a question, it answers it, and the answer
carries the licence line its sources require. It is not, and is not intended to
become, a data feed for resale.

That is partly a product decision and partly not a decision at all:

- **Fuel prices legally cannot be that.** MTS-K prices reach the service for one
  purpose — telling consumers what fuel costs right now. No redistribution in any
  form: not raw, not a table, not a comparison, not an average, not a chart, not a
  derived dataset, and never to the fuel industry or its IT providers. The
  Bundeskartellamt's guidance says the form makes no difference. So there will be
  no bulk fuel endpoint, no price history, no dataset export, no comparison
  product — not because it is unbuilt, but because building it would cost the
  licence to receive the data at all. See
  **[[Use case Fleet and logistics briefings]]** for what that means in a real
  product.
- **Several other sources carry conditions that travel.** DELFI realtime and a
  number of city and Land datasets are CC BY-SA, and share-alike follows anything
  derived from them. OpenStreetMap-derived results are ODbL 1.0, and a Derivative
  Database owes recipients the same § 4.6 offer ViaFrei makes. Autobahn GmbH
  publishes openly but publishes no reuse licence text, so redistribution beyond
  showing the answer is an open question with the publisher rather than something
  the absence of a licence permits.
- **The tools are shaped for people, deliberately.** A departure board caps at 15
  departures. Fuel caps at 10 stations inside 25 km. `check_autobahn_traffic` takes
  five roads. Those ceilings are the provider's terms and the product's intent
  agreeing with each other: they are what a person reads, not what a scraper wants.
  Do not expect them to be raised into a bulk interface.
- **No self-hosted ViaFrei.** The server is a hosted service and its source is
  closed. The bridge's `--url` is for a proxy in front of the service, not a way to
  run your own. What is public is what is meant to be: the tool names,
  descriptions, input schemas, result shapes and attribution lines — everything a
  client reads from `tools/list`.

Also not planned: a weather **forecast** (official warnings only), tickets or
fares, and outbound alerting — a watch reaches the conversation that opened it
and no inbox, no SMS and no webhook.

## How to influence it

Open an issue or a discussion on
[mavrovde/viafrei-mcp](https://github.com/mavrovde/viafrei-mcp/issues).

The single most useful report is **"the answer was wrong or useless"** — there is
an issue template for it. A tool that fails is something the server sees for
itself; a tool that answers confidently with the wrong thing is not, and that
report cannot be obtained any other way. Include what you asked and what came
back.

Anything key-shaped goes through the private channel in
[`SECURITY.md`](https://github.com/mavrovde/viafrei-mcp/blob/main/SECURITY.md)
instead — never a public issue.

## Next

- **[[Tools at a glance]]** — what exists today.
- **[[Test rounds]]** — how the answers are measured.
- **[[FAQ]]** — the questions this page raises.
