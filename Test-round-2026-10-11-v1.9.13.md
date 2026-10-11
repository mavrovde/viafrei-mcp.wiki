# Test round 2026-10-11: v1.9.13

A 300-question round against production at version 1.9.13. For the first time, **one model asked and a different model graded**. 260 of the questions were already asked in [[Test round 2026-10-09 v1.9.6]], so those compare one by one. ← [[Test rounds]]

## Method

| | |
|---|---|
| When | 2026-10-11, 11:15–11:29 Europe/Berlin, a Sunday morning |
| Questions | 300 in random order: 137 in German, 163 in English. 260 are the non-fuel questions of the 1.9.6 round. 40 new ones from the same 1000-question pool take the place of its fuel questions |
| Fuel | Not asked. Since 1.9.13 a clear fuel question makes the server fetch fresh prices from the provider. We do not send scripted fuel questions while that is being watched |
| Asker | One blind assistant, with only the question and the live 1.9.13 catalogue. One call at a time, one retry allowed, then a short final answer as it would give a person |
| Grader | A different model. It never called the server. It judged the server's answer against the key, and also whether the asker's final answer was faithful to it |
| Calls | 307, every one answered by server 1.9.13. No call was rate-limited |

## Headline: the same 260 questions, then and now

| Measure | 1.9.6 | **1.9.13** |
|---|---:|---:|
| Right tool | 100 % | **98.8 %** |
| Right arguments | 99.6 % | **85.1 %** |
| Correct and complete answer | 97.1 % | **99.6 %** |
| Credit line on every answer with data | 100 % | **100 %** |
| Answer in the asked language | 100 % | **87.3 %** |
| Minor / major / critical findings | 28 / 8 / 0 | **48 / 12 / 1** |

- **The server's answers are the best we have measured.** Over all 300, 99.6 % were correct and complete (279 of 280). On the shared questions, 6 answers that were wrong at 1.9.6 are now right, and none that was right is now wrong.
- **Edge cases and two-tool questions: 100 %.** Edge cases are ambiguous names, villages and spelling variants.
- **The asker made every major finding.** The arguments and language figures fell because of one habit of this asking model (below), not because the server changed.
- **The one critical finding is a timeout.** This round's grader counts a server timeout as critical; earlier rounds counted timeouts as major.

## The language finding

Most tools take an optional `language` argument, and German is the default. The asker passed it on the data tools but left it out on 40 calls for English questions, mostly to the "small" tools:

| Tool | Calls without it |
|---|---:|
| find_place | 10 |
| find_address | 8 |
| watch_situation | 7 |
| describe_location | 6 |
| get_driving_rules | 5 |
| stop_watch | 4 |
| others | 2 |

The server answered those in German, as documented. That one omission explains the whole drop in "right arguments" and "asked language". The asker also wrote two English refusals in German.

We count this against the product too. Real assistants skip optional arguments the same way, and a person who asks in English should not get German back. The fix starts with the tool descriptions, and may include inferring the language when none is given.

## Per tool (answers correct, same questions)

| Tool | 1.9.6 | **1.9.13** |
|---|---:|---:|
| check_transit_disruption | 85 % | **100 %** |
| describe_location | 86 % | **100 %** |
| check_road_status | 92 % | **100 %** |
| check_weather_warnings | 93 % | **100 %** |
| find_parking | 90 % | **95 %** |
| the other 14 tools | 100 % | **100 %** |

The groups are small (6 to 23 questions per tool), so one answer moves a tool's figure by 4 to 17 points.

## What got better since 1.9.6

- **Disruption summaries.** The confusing "late trips, of them … with a cancelled stop" wording is gone, and every disruption answer passed.
- **Weather.** No Land-wide all-clear from a single point.
- **Labels and roads.** No wrong administrative unit beside the Bundesland. No road answered for the wrong Land.
- **Timeouts.** Two of the last round's three are gone: departures at Fulda station and disruption around Aachen both answered first time.
- **Speed.** Per call, the median went from 529 to 447 ms and p95 from 3571 to 2487 ms. Departure boards' p95 fell from 10.0 s to 2.7 s.

## What is still wrong

**1. A charger timeout: 1 (critical).** Chargers around Ulm with "only available" were stopped after 10.9 s with a retry message. A retry with a smaller radius worked. This was also one of the three timeouts in the last round.

**2. The asker's majors: 12.**
- **Language: 9.** English questions answered in German, as above, plus one German question answered in English.
- **A rewritten credit line: 2.** The server credited the Berlin–Brandenburg transport association under CC BY 4.0. The asker's final answer named a different source and licence. The server's text was right, which is why the server tells assistants to show its credit line as it is.
- **No watch when asked for one: 1.** "Tell me when new warnings come" got a warning check, but no watch.
- **A road instead of a city: 1.** Parking near Bremen was asked for along the A1 instead.

**Smaller, on the server's side: 5.**
- "Richtung Görlitz" on the A4 cannot be honoured, and the list comes back alphabetical.
- St. Peter-Ording is reported as ambiguous, although all candidates are the same town.
- A weather warning shows its validity times with no date, in a result from the evening before.
- "Fürstenwalde" is refused as a disruption region instead of being mapped to its Kreis.
- "Is the A44 closed now?" for a place is answered from roadworks only. The answer says so.

## Performance

| Tool | p50 | p95 |
|---|---:|---:|
| check_transit_disruption | 728 ms | 7369 ms |
| find_charging_station | 1477 ms | 6469 ms |
| find_poi | 849 ms | 3977 ms |
| find_parking | 529 ms | 3019 ms |
| get_departures | 1286 ms | 2723 ms |
| find_place | 602 ms | 2280 ms |
| all other tools | 63–508 ms | under 1.2 s |

- **Overall:** per call, p50 447 ms, p95 2487 ms and p99 6214 ms.
- **No server errors.** Three calls ended with a tool error: the Ulm timeout, the Fürstenwalde refusal, and a watch refused for a station number the server does not know.

## Next

1. **Language:** tool descriptions say plainly to pass the user's language, and the server may infer it when none is given.
2. **Timeouts:** chargers around large towns at the default radius.
3. **Disruption regions:** map a town to its Kreis.
4. **Weather:** show the date beside a warning's times when it is not today.
5. **Parking:** honour or plainly refuse a direction, and treat a same-town multi-hit as one place.
6. **Fuel** comes back into the rounds once the on-ask refresh has been watched for a week.
