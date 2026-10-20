# Test round 2026-10-20: v2.2.14

A short round right after the 2.2 line closed: **1000 new questions** against production at version 2.2.14, half German and half English, over all 22 tools and random places in all 16 Länder. As in the 1.9 rounds, **one model asked and a different model graded**. ← [[Test rounds]]

## Method

| | |
|---|---|
| When | 2026-10-20, 08:26–08:58 Europe/Berlin, a Tuesday morning |
| Questions | 1000, all new. 500 in German, 500 in English. 655 everyday questions, 126 edge cases (typos, exonyms, junction names, villages, landmarks), 113 out-of-scope or vague questions, 106 that need two tools |
| Fuel | Not asked, and no fuel tool was called. Fuel prices may reach consumers live only, so a scripted round does not ask for them. Stored prices did appear inside a few "what is nearby" answers |
| Askers | Five blind assistants, 200 questions each, with only the question and the live 2.2.14 catalogue. One retry allowed, then a short final answer as they would give a person |
| Graders | A different model, one per batch. It never called the server. It judged the server's full answer against the key, whether the asker's final answer was faithful to it, and who caused each defect: the server, the asker or the key |
| Calls | 1092 calls, 981 of them answered by server 2.2.14 with a version stamp. 113 questions needed no call (out of scope, or one clarifying question) |

One thing about the recording client: it showed each asker only the first 6000 characters of an answer. 14 of the 1092 answers were longer. The graders read the full text, and an attribution line the asker could not see was not held against it.

## Headline

| Measure | German | English | **All** |
|---|---:|---:|---:|
| Right tool | 98.4 % | 99.0 % | **98.7 %** |
| Right arguments | 100 % | 99.6 % | **99.8 %** |
| Correct and complete answer | 83.5 % | 82.0 % | **82.8 %** |
| The assistant's final answer faithful to the server's | 94.2 % | 93.8 % | **94.0 %** |
| Credit line on every answer with data | 100 % | 99.8 % | **99.9 %** |
| Answer in the asked language | 100 % | 98.8 % | **99.4 %** |

- **Findings:** 236 minor, 19 major, 1 critical. All 19 majors are the server's. The one critical is the asker's: a road answer whose legal condition note was left out of the final answer.
- **No server error, no crash, no timeout.** Six calls came back as tool errors, each with a reason: an unknown spelling, a junction name passed as an address, three spellings of one stop that were not found, and one departure board the server could not read. That last one said plainly it was a fault on our side.
- **The grading was stricter than before, on purpose.** The graders were told to judge plausibility hard: a wrong plural, a German word in an English answer, a coverage sentence that contradicts the list below it, a relative date one day off. 175 of the 236 minor findings are such things. So 82.8 % does not compare with 1.9.17's 94.8 %. It counts many more small faults as "not correct and complete".

## Per tool (answers correct)

| Tool | Questions | **Correct** |
|---|---:|---:|
| find_sharing | 23 | **100 %** |
| check_station_facilities | 27 | **96.3 %** |
| get_train_departures | 66 | **95.5 %** |
| check_transit_disruption | 34 | **94.1 %** |
| watch_situation | 55 | **92.7 %** |
| check_autobahn_traffic | 48 | **91.7 %** |
| find_place | 23 | **91.3 %** |
| check_weather_warnings | 67 | **88.1 %** |
| get_driving_rules | 73 | **82.2 %** |
| find_charging_station | 61 | **82.0 %** |
| find_address | 32 | **81.2 %** |
| find_parking | 95 | **81.1 %** |
| describe_location | 21 | **81.0 %** |
| find_roadworks_ahead | 45 | **80.0 %** |
| get_departures | 24 | **75.0 %** |
| find_nearby | 37 | **73.0 %** |
| check_road_status | 110 | **69.1 %** |
| find_poi | 18 | **66.7 %** |
| find_hydrogen_station | 28 | **57.1 %** |

(Counted by the first tool called. stop_watch was called 24 times, always as the second step after a watch, so it has no row.)

The hydrogen figure is almost entirely one fault: a station changed yesterday was labelled "today". The road answers are the richest the server gives, many sources in one answer, and that is where most of the small faults collect.

## What is wrong, grouped by cause

Every server finding was traced to one of these causes, and each is now planned for 2.3.

1. **A fog driving note misquoted the road rules.** For a fog warning the server added "visibility under 150 m means at most 50 km/h". The rule is under **50 m**. The 150 m figure is the weather service's fog-warning threshold, not the law's. The error was on the cautious side, but a safety note may not misquote the law. It is already fixed for the next release.
2. **A near-miss spelling answered for another place, without saying so.** "Brunswick" gave car parks in a village near Kiel instead of Braunschweig. "Bennewitz, Landkreis Leipzig" gave Leipzig-Connewitz. "Sanssouci" gave a place in North Rhine-Westphalia, and Pirna was answered as Dresden. Bare names shared by several towns (Rotenburg, Nienburg) were resolved to one of them without naming it.
3. **"Which one do you mean?" did not accept its own answers.** Passing back the exact label the server had offered, such as a motorway junction with its road, returned the same question again. Only coordinates got out of the loop. An exact town name (Bitterfeld-Wolfen) was also refused as ambiguous.
4. **Some answers said one thing and listed another.** "I do not hold Land roads for Bavaria", followed by closures on Bavarian state roads. "No car park data" for a town where the previous answer listed car parks. Two road tools also disagreed about which Land roadworks they had for the same place.
5. **Headline counts that mislead.** 2,691 restrictions around the Brandenburger Tor, which is a whole city's feed and not news for one driver. "145 closures" that were mostly pavement and cycle-lane narrowings. "0 closures" above a listed full closure.
6. **Small rendering leaks.** A provider's empty fields printed as "null - null". A German placeholder printed as a detour road ("via entfällt"). Raw ids where a name belongs ("Umweltzone DE_BW_2", a charger called "5715"). East German postcodes without their leading zero. Hedged plurals ("1 site(s)"), the informal "du" in German, and "dry (Trocken)" in English.
7. **Relative dates one day off.** The hydrogen stations counted "today" from the data's own date, not from the calendar.
8. **An unknown motorway was answered as all clear.** "A34: nothing reported right now." There is no A34. The server should say so.
9. **Duplicates.** The same charging site twice under two spellings of one street, the same filling station twice, and the same bus departure twice.
10. **Data that should not rank.** A charger named "private, no public charging" in the public list, and chargers from a source that has stopped publishing ranked first. A propane dealer listed as a filling station and a parcel shop as a post office.
11. **Addresses missed in Lower Saxony and Brandenburg.** "Bahnhofstraße 5, Leer" and "Schulstraße 5, Uelzen" were not found, with no hint what to try, and the not-found answer carried no credit line.
12. **Transit gaps.** One departure board could not be read. No usable punctuality figure for Lower Saxony, because most of its trips give every stop the same time. No service alert for North Rhine-Westphalia in 14 days, which the answer honestly said means nothing. Some empty departure boards gave no hint why.
13. **Road watches cannot watch for a jam.** Asked "tell me if a jam builds up", a watch opens that reports closures and restrictions only. The confirmation does not say that jams are left out.
14. **A few slow answers.** The median call took 458 ms and p95 was 1.4 s, but three lookups took 6–8 s.

## The assistant's side

- 51 minor findings are the askers'. Most added a detail the server never gave ("north of Dresden", a route via Dortmund), or shortened a credit line.
- **One pattern needs a fix on our side too.** In six answers the assistant turned "we hold no low-emission-zone boundary here" into "you don't need a sticker". The server said explicitly that it does not mean there is no zone. That sentence will move to the top of the answer and into the note assistants are told to show verbatim.
- 10 findings are the key's. For "is the A661 clear, and where can I charge?" the key wanted the motorway tool first, but the road-status tool is just as right.

## Performance

| | |
|---|---|
| Calls | 1092 |
| Median | 458 ms |
| p95 | 1423 ms |
| Slowest | 8.4 s (a points-of-interest search) |
| Transport or HTTP failures | 0 |
| Server errors (5xx) | 0 |

## Next

The fourteen causes above are planned for 2.3, each as one rule for the whole country rather than a patch for the town where it was found. The next round re-asks these 1000 questions, so the two rounds compare directly. It will also swap the models: a less capable model will ask, the way many people's assistants do, and the most capable one will grade.
