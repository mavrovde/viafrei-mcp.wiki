# Test round 2026-10-09: v1.9.6

A fast round: **300 of the 1000 questions** from [[Test round 2026-10-07 v1.8.29]], about 30 % of each tool's share, asked of the production server at version 1.9.6. Every one of the 300 was graded in the last round too, so the two compare question by question. ← [[Test rounds]]

## Method

| | |
|---|---|
| When | 2026-10-09, 09:49–09:59 Europe/Berlin. This is a weekday morning; the earlier 1.8 rounds ran at night |
| Questions | 300, sampled per tool from the last round's 1000 and asked in random order: 137 in German, 163 in English. Answer key and grading as before |
| Askers | Three blind assistants, 100 questions each, with only the question and the live 1.9.6 catalogue |
| Calls | 315, every one answered by server 1.9.6 |

The three askers shared one internet address and sometimes hit the server's limit of 240 requests a minute per address. Those refused calls were asked again more slowly, and none of them is graded.

## Headline: the same 300 questions, then and now

| Measure | 1.8.29 | **1.9.6** |
|---|---:|---:|
| Right tool | 100 % | **99.7 %** |
| Right arguments | 98.6 % | **99.3 %** |
| Correct and complete answer | 90.5 % | **96.1 %** |
| Credit line on every answer with data | 100 % | **100 %** |
| Answer in the asked language | 99.7 % | **100 %** |
| Minor / major / critical findings | 64 / 27 / 0 | **36 / 12 / 0** |
| Latency per question, median / p95 | 499 / 3376 ms | **595 / 3490 ms** |

- 22 answers that were wrong at 1.8.29 are now right, and 6 that were right are now wrong (below).
- English answers are correct 97.5 % of the time (89.8 % before), German ones 94.5 % (91.4 %).
- Edge cases (ambiguous names, villages, spelling variants) are correct 94.4 % of the time (86.5 %). Questions that need two tools are still at 100 %.
- The one wrong tool, and one of the two wrong arguments, were the askers' own mistakes.

## Per tool (answers correct, same questions)

| Tool | 1.8.29 | **1.9.6** |
|---|---:|---:|
| find_poi | 67 % | **100 %** |
| check_station_facilities | 70 % | **100 %** |
| find_fuel_station | 67 % | **80 %** |
| find_cheapest_fuel | 79 % | **95 %** |
| get_departures | 89 % | **100 %** |
| find_address | 88 % | **100 %** |
| find_nearby | 91 % | **100 %** |
| find_sharing | 93 % | **100 %** |
| find_charging_station | 96 % | **100 %** |
| get_train_departures | 95 % | **100 %** |
| check_road_status | 92 % | **92 %** |
| find_parking | 95 % | **90 %** |
| check_weather_warnings | 100 % | **93 %** |
| describe_location | 100 % | **86 %** |
| check_transit_disruption | 92 % | **85 %** |
| check_autobahn_traffic, find_place, find_roadworks_ahead, get_driving_rules, watch_situation, stop_watch | 100 % | **100 %** |

The groups are small (7 to 23 questions per tool), so one answer moves a tool's figure by 4 to 14 points.

## What got better since 1.8.29

- **Points of interest by name.**
  - Companies, landmarks and stores are found: the Volkswagen plant in Wolfsburg, Siemens in Erlangen, IKEA Bremen with its address.
  - English category words work ("pharmacy").
- **Station facilities.** The Frankfurt (Main) Hbf answers that presented two lifts as the whole station now pass. A bare "Hbf" gets a "which one?" instead of a guess.
- **Departure boards.**
  - You can ask for a train type ("next ICE"). The slow tail is gone: p95 went from 9.2 s to 1.6 s.
  - A bus filter no longer lets S-Bahn rows through, and night trams are kept.
- **Fuel.**
  - The two fuel tools no longer promise each other's coverage.
  - A Kreis is searched as a circle and the answer says so.
  - Stale prices are labelled "not current" every time.
- **Places.** "Frauenkirche Dresden" is no longer matched to a village in Bavaria, and "Frankfurt Flughafen" resolves to the airport.

## What is still wrong (12 major findings)

**1. Timeouts: 3.** In three calls the server stopped a query after 10 s and asked to retry: chargers around Ulm, departures at Fulda station and disruption around Aachen. Each worked on the retry, but one retry also took 10 s.

**2. Fuel coverage holes: 3.** No priced station was found near Unna, Bamberg or Hilden. The answers say so honestly, but an answer should exist in towns that size.

**3. A Land-wide all-clear from one point: 1.** Asked about a severe storm warning for all of Schleswig-Holstein, the answer said there was none, but it had checked only the warning area at the Land's centre point. That is a safety-relevant overstatement, and the first fix to make.

**4. Wrong or contradictory labels: 2.**
- A position in Leipzig showed a neighbouring Land as its administrative unit, beside the correct Bundesland.
- The disruption summary for Berlin says "242 trips late, of them 546 with a cancelled stop". The two figures are counted differently, and the wording makes the second look like part of the first.

**5. A road number in the wrong Land: 1.** A question about the L1025 in Lower Saxony was answered for the L1025 in Thuringia. The answer named the Land, but it did not say whether anything was known for the one asked about.

**6. Rest areas: 1.** Parking "rest areas around Bremen" returned none, because none of our parking sources carries that category yet. The tool's description should say so.

**7. An asker's own mistake: 1.** A service station was looked up as a parking rest area.

**Smaller:**
- A P+R fallback from OpenStreetMap appears for some towns but not others.
- A train or bus is listed twice on some boards.
- Raw provider codes appear in some closure lines.
- "Frankfurt" is taken as Frankfurt am Main without saying so.
- English answers carry one fuel note in German.

## Performance

| Tool | p50 | p95 |
|---|---:|---:|
| find_charging_station | 1906 ms | 10861 ms |
| get_departures | 2139 ms | 10009 ms |
| check_transit_disruption | 1534 ms | 6538 ms |
| find_poi | 1370 ms | 3761 ms |
| find_parking | 516 ms | 2442 ms |
| get_train_departures | 659 ms | 1615 ms |
| all other tools | 67–748 ms | under 1.3 s |

- **Overall:** per call, p50 529 ms and p95 3571 ms. This round ran on a weekday morning, the earlier ones at night.
- **No server errors.** Seven calls ended with a tool error: the three timeouts above, and four argument or place refusals that the askers then corrected.

## Next

1. **Weather:** a Land or a district is checked over its whole area, not at one point.
2. **Timeouts:** chargers with "only available", departures at large stations, and disruption in big regions.
3. **Labels:** the administrative unit beside the Bundesland, and the wording of the cancelled-stop count.
4. **Roads:** answer for the Land that was asked about.
5. **Fuel:** coverage in mid-sized towns.
6. **Parking:** say plainly that rest areas are not yet covered.
