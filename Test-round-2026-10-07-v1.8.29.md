# Test round 2026-10-07: v1.8.29

**The same 1000 questions** as [[Test round 2026-10-06 v1.8.17]], in the same order, with the same answer key and the same grading, asked of the production server at version 1.8.29 one day and twelve patch releases later. ← [[Test rounds]]

## Method

| | |
|---|---|
| When | 2026-10-07, 22:57–23:25 Europe/Berlin, so night conditions like the previous round |
| Questions | The previous round's 1000, unchanged. All 1000 expected arguments were re-checked against the 1.8.29 tool schemas, and none was invalid |
| Askers | Ten blind assistants, 100 questions each, with only the question and the live 1.8.29 catalogue |
| Calls | 1065, every one answered by server 1.8.29 |

## Headline: then and now

| Measure | 1.8.17 | **1.8.29** |
|---|---:|---:|
| Right tool | 99.1 % | **99.6 %** |
| Right arguments | 98.1 % | **98.6 %** |
| Correct and complete answer | 73.9 % | **91.6 %** |
| Credit line on every answer with data | 99.9 % | **100 %** |
| Answer in the asked language | 94.0 % | **99.8 %** |
| Minor / major / critical findings | 291 / 200 / 12 | **217 / 71 / 0** |

German and English answers are now equally good: 92.2 % and 90.9 % correct, both 99.8 % in the asked language. Edge-case questions (ambiguous names, villages, spelling variants) are correct 87.2 % of the time, and questions that need two tools 100 % of the time.

## The six root causes of the last round

| Root cause | Then | Now |
|---|---|---|
| Disruption checks time out for large regions | 21 major or critical, 12 of them critical | **Fixed.** One timeout in 45 calls, answered on retry. Median 10.1 s → 0.5 s |
| "Right now" lists future closures | 27 majors in the motorway tool | **Fixed.** The motorway tool is at 98 % correct |
| Charger "free" on old readings | 21 majors | **Fixed.** 94 % correct; no stale "free" finding |
| Places resolved wrongly | about 35 majors | **Mostly fixed.** Addresses 25 % → 89 %, places 54 % → 98 % correct. About 8 edge cases remain |
| Coverage gaps as "nothing here" | 64 majors | **Parking fixed** (45 % → 91 %, with OpenStreetMap car parks). **Fuel still open** (below) |
| Answers leave out what was asked | about 33 | **Fixed.** Coordinates, the Land and follow-up ids are in the text |

## Per tool

| Tool | correct then | **correct now** |
|---|---:|---:|
| find_fuel_station | 55 % | **62 %** |
| find_poi | 77 % | **83 %** |
| find_cheapest_fuel | 75 % | **84 %** |
| find_roadworks_ahead | 88 % | **85 %** |
| check_station_facilities | 97 % | **88 %** |
| find_address | 25 % | **89 %** |
| find_parking | 45 % | **91 %** |
| get_departures | 88 % | **93 %** |
| find_charging_station | 70 % | **94 %** |
| find_nearby | 75 % | **94 %** |
| check_road_status | 81 % | **95 %** |
| check_transit_disruption | 52 % | **95 %** |
| describe_location | 83 % | **96 %** |
| find_sharing | 90 % | **96 %** |
| get_driving_rules | 97 % | **97 %** |
| get_train_departures | 94 % | **97 %** |
| find_place | 54 % | **98 %** |
| check_weather_warnings | 92 % | **98 %** |
| check_autobahn_traffic | 49 % | **98 %** |
| stop_watch | 88 % | **100 %** |
| watch_situation | 100 % | **100 %** |
| no tool needed | 100 % | **100 %** |

## What is still wrong (71 major findings)

**1. Fuel: 25 of the 71.**
- **Stale prices.** About half the fuel answers said that some prices were more than 24 hours old.
  - The answers are honest about it: every price carries its age, and a stale price is never ranked with a current one. A city answer with a single day-old price is still not much use.
  - The prices come from the official price feed under its consumer-use terms, one request at a time, with a minimum interval.
  - Opening hours now share that same request budget. That improved opening hours, and it is the likely reason fewer prices are fresh; we are re-weighing the split.
- **The two fuel tools disagreed about coverage.** In several large cities `find_fuel_station` said "we do not watch this area yet" while `find_cheapest_fuel` answered from prices it held. We are treating that as a bug.
- **Holes.** Some towns had no priced station nearby at all.

**2. Lift inventories that look complete but are not: 5.** At some big main stations the published facility list holds only two or three lifts, or none, and the answer presented that as the whole station. For a wheelchair or a pram that matters. Answers will say when a list is implausibly short.

**3. Planned roadworks that read as a full closure: 6.** Long-running sites were described as "3 of 3 lanes closed" together with an 80 km/h limit. The lane fields need re-reading. Also, the answer should say when nothing was found in the Land that was asked about.

**4. Landmarks and companies: 7.**
- A famous hotel, a car plant, a trade-fair site and a hospital under the category `healthcare` were not found.
- "pharmacy" found nothing where "Apotheke" worked.

**5. Place edge cases: about 8.**
- A church name matched to a village of the same name in another Land.
- A bare "Hbf" picked without asking.
- A district of a named town treated as ambiguous across Germany.
- "X, Hauptbahnhof" resolved to the tram stop instead of the station.

**6. Departure boards: 5.** "Next ICE" cannot be asked for, because there is no train-type filter. The bus filter let S-Bahn rows through.

**Smaller:**
- A nearest-junction answer 44 km out.
- Car parks named only by number.
- Lorry parks listed twice, once per source.
- A shared-bike answer that did not say docks are not published for that operator.

## Performance

| Tool | p50 | p95 | p95 at 1.8.17 |
|---|---:|---:|---:|
| get_train_departures | 2169 ms | 9204 ms | 5616 ms |
| check_transit_disruption | 532 ms | 5668 ms | 10087 ms |
| get_departures | 2207 ms | 5369 ms | 4373 ms |
| find_address | 92 ms | 4903 ms | 105 ms |
| find_poi | 1022 ms | 3201 ms | 2268 ms |
| all other tools | 67–677 ms | under 2.4 s | |

- **Faster:** the disruption check, which was the worst latency problem of the last round.
- **Slower:**
  - The train board is now the slowest tool, with a long tail. It is a candidate for caching per station and hour.
  - `get_departures` gives more complete answers by joining the stops of one station. Its median doubled.
  - Address search finds far more addresses, and costs a slow tail for that.
- **Overall:** per call, p50 455 ms and p95 3255 ms. There were no server errors under ten parallel askers.

## Next

1. **Fuel:** freshness, and one coverage statement shared by both tools.
2. **Station facilities:** say when the list is incomplete.
3. **Planned roadworks:** the lane wording.
4. **Search:** landmark and company names; English category words.
5. **Places:** the remaining edge cases.
6. **Train boards:** a train-type filter and latency.
