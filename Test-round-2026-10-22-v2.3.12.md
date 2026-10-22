# Test round 2026-10-22: v2.3.12

A round in the middle of the 2.3 line: **1000 new questions** against production at version 2.3.12, half German and half English, over all 22 tools and random places in all 16 Länder. This time **the models were swapped**: a less capable model asked, the way many people's assistants do, and the most capable model graded. ← [[Test rounds]]

## Method

| | |
|---|---|
| When | 2026-10-22, 08:08–08:27 Europe/Berlin, a Thursday morning |
| Questions | 1000, all new. 500 in German, 500 in English. Everyday questions, edge cases (typos, junction names, villages, landmarks), out-of-scope or vague questions, and questions that need two tools. Two new kinds: amenities at parking and rest areas, and train departure boards |
| Fuel | Not asked, and no fuel tool was called. Fuel prices may reach consumers live only, so a scripted round does not ask for them. Stored prices did appear inside a few "what is nearby" answers |
| Askers | Five blind assistants of a **smaller model**, 200 questions each, with only the question and the live 2.3.12 catalogue. One retry allowed, then a short final answer as they would give a person |
| Graders | The **most capable model**, one per batch. It never called the server. It judged the server's full answer against the key, whether the asker's final answer was faithful to it, and who caused each defect: the server, the asker or the key |
| Calls | 1060 calls, every one answered by server 2.3.12. 98 questions needed no call (out of scope, or one clarifying question) |

The recording client showed each asker the first 12 000 characters of an answer (6000 in the last round). No answer was longer, so the askers saw every answer in full.

## Headline

| Measure | German | English | **All** |
|---|---:|---:|---:|
| Right tool | 98.4 % | 98.8 % | **98.6 %** |
| Right arguments | 99.2 % | 98.3 % | **98.7 %** |
| Correct and complete server answer | 94.7 % | 93.4 % | **94.1 %** |
| The assistant's final answer faithful to the server's | 88.2 % | 86.8 % | **87.5 %** |
| Credit line on every answer with data | 100 % | 99.6 % | **99.8 %** |
| Answer in the asked language | 98.0 % | 97.6 % | **97.8 %** |

- **The server got better.** 94.1 % of its answers were correct and complete, under the same strict grading as 2.2.14 (82.8 %). Its major findings fell from 19 to 13 per 1000 questions, and none of them is critical.
- **The smaller asker made most of the mistakes.** 57 of the 70 major findings and all 26 critical ones are the asker's. In every critical case the assistant left a legal condition note out of its final answer, although the server sent it and the instructions say to show it word for word. That is why "faithful" fell from 94.0 % to 87.5 %. The server did not change there; the asking model did.
- **No server error, no crash, no timeout.** 23 calls came back as tool errors, each with a reason: a place outside Germany, a motorway passed where a point was needed, an unknown spelling, or arguments outside the schema (a 10-hour departure window when the limit is 2 hours).

## Per tool (server answers correct)

| Tool | Questions | **Correct** |
|---|---:|---:|
| find_place | 34 | **100 %** |
| find_hydrogen_station | 17 | **100 %** |
| check_transit_disruption | 34 | **100 %** |
| find_nearby | 25 | **100 %** |
| check_station_facilities | 11 | **100 %** |
| describe_location | 23 | **100 %** |
| get_train_departures | 100 | **97.0 %** |
| check_weather_warnings | 65 | **96.9 %** |
| find_address | 29 | **96.6 %** |
| check_road_status | 87 | **95.4 %** |
| find_sharing | 21 | **95.2 %** |
| check_autobahn_traffic | 63 | **95.2 %** |
| find_parking | 149 | **94.6 %** |
| find_poi | 23 | **91.3 %** |
| find_charging_station | 50 | **90.0 %** |
| get_driving_rules | 72 | **88.9 %** |
| find_roadworks_ahead | 41 | **85.4 %** |
| watch_situation | 38 | **81.6 %** |
| get_departures | 20 | **80.0 %** |

(Counted by the first tool called. stop_watch was only ever called as the second step after a watch, so it has no row.)

Road status rose from 69.1 % to 95.4 %, hydrogen from 57.1 % to 100 %, and points of interest from 66.7 % to 91.3 %: the causes the last round named for them are fixed. Watches stay low because they still cannot watch for a jam.

## What is wrong, grouped by cause

Every server finding was traced to one of these causes, and each is planned for 2.3 as one rule for the whole country.

1. **Credit lines that assistants drop.** The traffic and weather answers start their credit line with "Stand 08:11 · Verkehrsdaten: …", with no "Quelle:" label. The smaller asker dropped exactly that unlabelled part every time: 24 times entirely, 107 times shortened. Answers whose line starts with "Quelle:" kept it. Every credit line will start with the label.
2. **A source we hold was called "not current".** In about two dozen closure answers, the motorway traffic messages were listed as "not queried: data not current". The feed was running. Our freshness rule expected an update every minute, while the shared pull schedule refreshes it every three to four minutes. So for about a third of the day the answer left out a source it had. The same rule hid public-transport delay data and two bike-sharing feeds for shorter spells. Freshness will be judged against the schedule we actually run.
3. **Place lookups that went wrong.** "Schmölz, Knappenweg" was answered with a Knappenweg stop in another region. A stop the train board found at once was declared absent by the bus board. "Uelzne" and "Plaune" were unknown, while "Garbsne" resolved to Garbsen. A district name did not lead to the town of that name inside it. A bare street name and a bare town name shared by several places were resolved without saying so. One list of choices offered the same town four times.
4. **Wrong labels on junctions.** Berlin junctions on the A111 were labelled Brandenburg, an A995 junction was labelled A8, and one junction label the server offered could not be looked up when passed back.
5. **Parking that read as "no car parks".** With a filter for free spaces or facilities, five towns (among them Neumünster, about 80 000 inhabitants) got "none of them is recorded as a car park" and no list. The asker concluded the town has none. Private lots also appeared as public car parks, and a park-and-ride site from another Land's register showed up in Baden-Württemberg.
6. **"No roadworks" with no source behind it.** For some towns the answer said no roadworks without naming any source that covers the town. For towns next to Frankfurt it said Frankfurt's city data was stale, although that feed never covered them.
7. **Road answers that contradict themselves.** A traffic-light headline saying "jam" above "0 jams", a listed roadworks beside "0 roadworks", entries listed twice, alternating one-lane traffic counted as a closure, and a federal road's works in a motorway's list.
8. **Watches.** A watch still cannot watch for a jam. In one case, stopping a watch straight after opening it answered "no watch is running". The cause is not proven yet; the request log will carry enough to tell next time.
9. **Small wording faults.** A raw connector code instead of its name, a raw replacement-bus headsign, a bike station named with a list of cities, fuel prices in "what is nearby" without the fuel grade, and one plural for a single site.
10. **The low-emission-zone list** will be checked against the federal environment agency's list. The grader questioned two cities, and the answers for both hedged correctly.

## The assistant's side

- **Legal notes left out (26 critical).** Road-weather, camera, low-emission-zone and watch notes were dropped or paraphrased. The server sends them in a separate field marked "show verbatim". A smaller model follows that less reliably. We will put the note's first words into the answer text itself, so dropping it also visibly cuts the answer.
- **Wrong language (19 major).** English questions answered in German and the other way round. Every tool takes a language argument, and the server answered in the language it was given. The asker either passed the wrong one or wrote its own summary in the other language.
- 10 minor findings are invented detail ("clearly worse than usual") the server never gave.
- 3 findings are the key's: two sound tool choices the key did not expect, and one key that was too narrow.

## Performance

| | |
|---|---|
| Calls | 1060 |
| Median | 566 ms |
| p95 | 1665 ms |
| Slowest | 7.7 s (a pharmacy search in a village) |
| Transport or HTTP failures | 0 |
| Server errors (5xx) | 0 |

The median rose from 458 ms to 566 ms. The answers carry more now (amenities at rest areas, the motorway traffic-light summary). The slowest calls are a village POI search and the road status around the Brandenburger Tor, which reads a whole city's feed.

## Next

The ten causes above are planned for 2.3, each as one rule for the whole country. The next round keeps the smaller model as the asker. An assistant that a smaller model drives must still pass on the credit and the legal notes.
