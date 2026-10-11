# Test round 2026-10-11: v1.9.17

The largest round yet: **2995 new questions** against production at version 1.9.17, half German and half English, generated at random over every tool and all 16 Länder. As in [[Test round 2026-10-11 v1.9.13]], **one model asked and a different model graded**. This time ten askers and graders worked in parallel. ← [[Test rounds]]

## Method

| | |
|---|---|
| When | 2026-10-11, about 22:00–23:05 Europe/Berlin, a Sunday evening |
| Questions | 2995, all new. 1498 in German, 1497 in English. 1861 everyday questions, 481 edge cases (typos, missing umlauts, villages, landmarks, street addresses, border points), 360 out-of-scope or vague questions, 293 that need two tools |
| Fuel | Not asked. Since 1.9.13 a clear fuel question makes the server fetch fresh prices from the provider, and we do not send scripted fuel questions while that is being watched. Stored prices did appear in "what is nearby" answers |
| Askers | Blind assistants with only the question and the live 1.9.17 catalogue. One retry allowed, then a short final answer as they would give a person |
| Graders | A different model. It never called the server. It judged the server's answer against the key, whether the asker's final answer was faithful to it, and who caused each defect: the server, the asker or the key |
| Calls | 3232 answered calls, every one by server 1.9.17. The ten askers shared one address and regularly hit the server's rate limit; those calls were repeated and are not counted |

## Headline

| Measure | German | English | **All** |
|---|---:|---:|---:|
| Right tool | 98.8 % | 99.1 % | **98.9 %** |
| Right arguments | 97.5 % | 95.8 % | **96.6 %** |
| Correct and complete answer | 95.0 % | 94.6 % | **94.8 %** |
| The assistant's final answer faithful to the server's | 93.5 % | 93.7 % | **93.6 %** |
| Credit line on every answer with data | 100 % | 99.9 % | **100 %** |
| Answer in the asked language | 99.9 % | 98.3 % | **99.1 %** |

- **Findings:** 532 minor, 145 major, 1 critical. 94 of the majors are the server's, 51 the asker's. The one critical is the asker's: a "what is nearby" answer that showed fuel prices but dropped the consumer-information note the server sent with them.
- **No server error, no crash.** One search timed out after 10.3 s, stopped cleanly and told the assistant how to narrow it; the narrower retry answered in under a second.
- **This round is harder than the last, on purpose.** 1.9.13 re-asked questions we already knew. This round asked 3000 new ones, full of the cases that break place lookup. So 94.8 % does not compare with 1.9.13's 99.6 %; it measures a different, harder set.

## Per tool (answers correct)

| Tool | Questions | **Correct** |
|---|---:|---:|
| check_station_facilities | 150 | **100 %** |
| stop_watch | 30 | **100 %** |
| check_autobahn_traffic | 216 | **99.1 %** |
| check_weather_warnings | 189 | **98.9 %** |
| get_train_departures | 177 | **98.8 %** |
| get_driving_rules | 148 | **98.6 %** |
| find_charging_station | 141 | **98.5 %** |
| check_transit_disruption | 121 | **97.5 %** |
| watch_situation | 94 | **96.8 %** |
| find_place | 132 | **94.7 %** |
| find_parking | 158 | **94.3 %** |
| check_road_status | 281 | **94.1 %** |
| get_departures | 206 | **93.1 %** |
| find_roadworks_ahead | 147 | **92.5 %** |
| describe_location | 66 | **90.9 %** |
| find_nearby | 66 | **90.6 %** |
| find_poi | 222 | **87.1 %** |
| find_address | 97 | **83.2 %** |

The live data is strong: traffic, weather, stations, rules, chargers and trains are all at 97–100 %. The weak end is everything that turns free text into a place.

## What is wrong, grouped by cause

Every server finding was traced to one of these causes, and each is now planned for 2.0.

1. **Points of interest are matched by name, not by kind.** A search for a doctor, a vet, a public toilet, a swimming pool, a supermarket or a post office finds nothing, or something merely named alike, even where the map has plenty. English words for kinds ("bakery", "cinema") miss until the German word is used. Some famous landmarks are not found.
2. **A named stop becomes a different stop.** "Magdeburg, Alter Markt" was answered from another stop, "Düsseldorf Heinrich-Heine-Allee" from the main station, and a few central bus hubs are not known at all. The answer did not say a different stop was used.
3. **Street addresses with an unmapped house number.** Every Land's addresses are loaded and the street is there, but when the exact number is not in OpenStreetMap the answer is a bare "not found". It should offer the nearest mapped number on that street. When two towns share a name, one was picked without saying so.
4. **Landmarks resolve to the town centre or a namesake.** "Nuremberg Airport" was measured from the city centre, "Fulda station" and "Worms station" from the stadium, and "Ulm Münsterplatz" from a Münsterplatz in Mainz.
5. **Road headlines contradict their lists.** Some answers say "0 closures" while listing full closures filed as restrictions, or count closures that the list then leaves out because roadworks fill it.
6. **Hamburg city roadworks refuse Hamburg's own districts.** The tool answers for Hamburg, then turns down Blankenese, Harburg, Bergedorf, Wandsbek, Rahlstedt, Fuhlsbüttel and the airport as "another place".
7. **Disruption alerts in the wrong Land.** Alerts that name only line numbers were listed under a neighbouring Land.
8. **Motorways and junctions missing from place lookup.** "A7" is not found where "A 7" is, and some junctions are not in the index.
9. **Parking near a place drops the city car parks** when park-and-ride sites exist further out.
10. **The same place offered twice as "which one do you mean?"** A Land listed twice, or a town against its own stations, in one case in a loop.
11. **Location descriptions near borders and islands** named the wrong Land or district.
12. **Smaller ones:** coaches labelled as trains, a watch confirmation that does not repeat the condition it applies, a few old time stamps without a "stale" note, a broken character in one city's road text, and roadworks valid only on Wednesdays counted on a Sunday.
13. **What the tool descriptions do not say.** Assistants refused hotel searches the tools can do, did not know about traffic cameras in Hamburg, and left out watch conditions the tools support. The descriptions will say so plainly.

## The assistant's side

The asker's mistakes are not server defects, but each is a way a real assistant can fail with our answers:

- **Credit lines rewritten.** Shortened to "see the result", the wrong source named, or one open-data licence replaced by another. The server's credit line was right every time. Show it as it is.
- **A legal note dropped.** Eight answers showed fuel prices and left out the note that the data is for consumer information only. The note stays in German, because the obligation is German.
- **Language.** About forty English questions got a German answer, mostly because the asker left out the optional `language` argument and the server defaults to German. 2.0 will infer the language when none is given.

## Performance

| Tool | Median | p95 |
|---|---:|---:|
| get_departures | 959 ms | 3297 ms |
| find_poi | 865 ms | 2788 ms |
| find_parking | 549 ms | 2725 ms |
| find_charging_station | 877 ms | 2461 ms |
| find_nearby | 602 ms | 2151 ms |
| check_transit_disruption | 213 ms | 1336 ms |
| all other tools | 61–533 ms | under 1.4 s |

- **Overall, per call:** median 413 ms, p95 1.77 s, p99 3.39 s. That is faster than 1.9.13 (447 ms and 2.49 s), with ten askers at once instead of one.
- **Eight calls over 5 seconds,** four of them place searches.

## Next

1. **Place lookup:** landmarks, stops, Länder, junctions and border points, fixed once in the shared resolver, which helps five tools at once.
2. **Points of interest by kind**, in German and English.
3. **Road headlines** that count closures right, and **Hamburg's districts**.
4. **Parking** that shows the nearest car parks of every source, and **addresses** that fall back to the street.
5. **Tool descriptions** that say what the tools can do, and a language default taken from the question.
6. **The same questions again** against 2.0 before it ships.
