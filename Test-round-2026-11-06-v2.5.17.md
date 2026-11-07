# Test round 2026-11-06: v2.5.17

A fast round: **100 new questions** against production at version 2.5.17, half German and half English, over 21 of the 24 tools (fuel left out) and random places across all 16 Länder. **One blind asker**, not ten, so this round's latency compares with the pre-2.5.14 rounds rather than with 2.5.14's parallel ones. ← [[Test rounds]]

## Method

| | |
|---|---|
| When | 2026-11-06, 20:16–20:24 Europe/Berlin, a Friday evening (8 minutes, one asker) |
| Questions | 100, all new. 50 German, 50 English. Same generator and templates as 2.5.14, new seed |
| Askers | **One** blind assistant of a smaller model, only the question and the live 2.5.17 catalogue, no answer key. Up to two calls per question, then a short final answer as it would give a person |
| Graders | The most capable model, same strict rules as 2.5.14 and the 2.5.16 spot check: every small fault counts, and each is attributed to the server, the asker or the key |
| Calls | 108 calls, 3 recovered tool errors (an invalid watch condition, a wrong parking-kind filter, a stop name that needed `place` instead), 3 questions needing no call (out of scope) |

A single asker meant no rate limiting and no session problems this time — both client issues from 2.5.14 were specific to ten askers sharing the pacing lock.

## Headline

| Measure | German | English | **All** |
|---|---:|---:|---:|
| Right tool | 100 % | 100 % | **100 %** |
| Right arguments | 94.0 % | 98.0 % | **96.0 %** |
| Correct and complete server answer | 95.7 % | 89.8 % | **92.7 %** |
| Server answer with **no major finding** | — | — | **93.0 %** |
| The assistant's final answer faithful to the server's | 84.0 % | 88.0 % | **86.0 %** |
| Credit line on every answer with data | 100 % | 93.5 % | **96.7 %** |
| Answer in the asked language | 100 % | 100 % | **100 %** |

- **Server answers are back up near 2.3.12's level** (94.1 %) under the same strict grading that put 2.5.14 at 52.1 %. At this size the two outlier tools (`check_road_status` and the future-dated long-distance board, below) account for most of the gap to 100 %.
- **No server critical finding.** Both critical findings are the asker's: a DWD frost warning's binding "winter tyres mandatory" note (§ 2 Abs. 3a StVO) was dropped from the final answer while the person said they were driving that day.
- **No server error, no crash, no timeout, no HTTP 429.**

## Per tool (server answers, tools with 2+ questions)

| Tool | Questions | **Correct and complete** |
|---|---:|---:|
| find_parking | 13 | **100 %** |
| get_train_departures | 11 | **72.7 %** |
| find_place | 8 | **100 %** |
| find_speed_cameras | 8 | **100 %** |
| check_autobahn_traffic | 8 | **100 %** |
| check_weather_warnings | 7 | **100 %** |
| find_charging_station | 7 | **100 %** |
| check_road_status | 6 | **33.3 %** |
| find_poi | 5 | **100 %** |
| find_roadworks_ahead | 3 | 100 % |
| get_departures | 3 | 100 % |
| find_address | 3 | 100 % |
| watch_situation | 3 | 100 % |
| find_hydrogen_station | 2 | 100 % |
| get_driving_rules | 2 | 100 % |
| find_sharing | 2 | 100 % |
| describe_location | 2 | 100 % |

(Nine tools asked once each are not shown; all were correct and complete except `get_train_departures`'s sibling `describe_station`, which was fine too.)

## What is wrong, grouped by cause

**Server, 7 major, 0 critical:**

1. **A road that does not pass the named town still gets a plain "no closures."** Four of the six town-level `check_road_status(road, place)` calls hit this: A8 near Plauen, A61 near Dresden, A13 near Stendal, A2 near Lüneburg. The two Land-level calls in the round were clean — a whole Land is large enough that the road genuinely runs through it. **Same cause as 2.5.14 and the 2.5.16 spot check, still unfixed at 2.5.17.**
2. **Long-distance departures for a future time fail at three major hubs.** `get_train_departures` with a future `when` plus `categories=[ICE, IC]` answered "the DB timetable interface does not carry this station" for Kassel-Wilhelmshöhe, Magdeburg Hbf and Berlin Hbf — three unmistakably major stations. A plain "now" departures call for Kassel-Wilhelmshöhe in the same round returned a normal, populated board, so the data exists; the fault is specific to the future-time-plus-category-filter combination, not the station lookup. **This is a new cause**, not on the 2.5.14/2.5.16 list.

**Asker, 3 major, 2 critical, 19 minor:** the single biggest fault (10 of 31 findings) was dropping the DELFI realtime CC BY-SA share-alike notice while showing realtime delays. Three answers dropped the source line entirely. Two dropped the frost-warning winter-tyre note (critical, above). A few two-tool answers trimmed away the heavy-transport roadworks note or the road-weather disclaimer that single-tool answers in the same round kept. Four small wrong-argument slips were all caught and corrected within the same question, with no effect on what the person was told. Full breakdown: see the grading notes.

**Not seen this round**, though all four were common at 2.5.14: a "none found" that names no register, an ended item shown as current, a step-free claim contradicted by lift data, a departure board mislabelling a tram as a train. At 100 questions this is as expected — those causes were roughly 1-in-25 to 1-in-40 at 2.5.14's scale.

## Performance

| | |
|---|---|
| Calls | 108 |
| Median | 848 ms |
| p95 | 2.9 s |
| Slowest | 9.3 s |
| Transport or HTTP failures | 0 |
| HTTP 429 | 0 |

With one asker instead of ten, this round's latency sits between 2.3.12 (566 / 1665 ms) and 2.5.14's parallel figure (930 / 3601 ms) — closer to the single-asker rounds, as expected.

## Next

The road/place-mismatch cause has now survived three rounds unfixed (2.5.14, the 2.5.16 spot check, 2.5.17) — it is the most reproducible server defect found so far. The future-dated long-distance departure failure is new and worth a focused re-ask at a larger sample to see how many stations it hits.
