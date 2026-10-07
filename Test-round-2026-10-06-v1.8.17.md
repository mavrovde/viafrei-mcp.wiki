# Test round 2026-10-06: v1.8.17

**1000 questions**, 500 in German and 500 in English, asked of the production server at version 1.8.17 and graded strictly. ← [[Test rounds]]

## Method

| | |
|---|---|
| When | 2026-10-06, 21:52–22:17 Europe/Berlin, so evening and night conditions |
| Questions | 1000, written against the public catalogue: 756 normal, 140 edge cases (ambiguous names, villages, spelling variants), 48 needing two tools, 56 out of scope (45 where calling no tool is right). Every one of the 21 tools has at least 10 questions |
| Order | Shuffled, with no two fuel questions adjacent |
| Askers | Ten blind assistants, 100 questions each. They saw the question and the catalogue, never the key, and were allowed one assistant-style retry |
| Grading | Right tool; right arguments; a correct and complete answer; a credit line; the asked language; a severity of none, minor, major or critical |

## Headline

| Measure | de | en | all |
|---|---:|---:|---:|
| Right tool | 99.4 % | 98.8 % | **99.1 %** |
| Right arguments | 98.5 % | 97.7 % | **98.1 %** |
| Correct and complete answer | 73.7 % | 74.2 % | **73.9 %** |
| Credit line present | | | **99.9 %** |
| Answer in the asked language | 97.6 % | 90.4 % | **94.0 %** |

| Severity | none | minor | major | critical |
|---|---:|---:|---:|---:|
| All 1000 | 497 | 291 | 200 | **12** |

**Latency:** p50 394 ms, p95 4285 ms, p99 10.1 s per call. There were no server errors.

## The six root causes behind most wrong answers

1. **Disruption checks timed out for large regions (all 12 criticals).** `check_transit_disruption` hit its 10 s limit for Bayern, Niedersachsen, NRW, Schleswig-Holstein, Hamburg, München, Köln, Frankfurt, Stuttgart, the Rhein-Main and Ruhr areas and one Kreis. *Fixed in 1.8.18 and 1.8.19: on a re-ask that night all twelve answered in 0.5–1.1 s.*
2. **"Right now" motorway answers listed closures that start days or months later.** About a fifth of the listed closures had a future start time.
3. **Charger status was shown as "free" on readings hours or days old,** with no age marker.
4. **Places resolved wrongly or not at all.** Examples:
   - a bus station 500 km from the town asked about;
   - big main stations missing from their own candidate list;
   - addresses found only 25 % of the time, including the catalogue's own example;
   - road status answered from another Land's road of the same number, without saying so.
5. **Coverage gaps presented as "nothing here".** No car park at all in a dozen large cities. No fuel prices in areas nobody had asked about yet.
6. **Answers left out what was asked:** no coordinates in the text, no stop or site id for a follow-up question, lists cut short without saying so.

**Smaller defects that recurred:**
- **Untranslated provider text:** German provider text appeared untranslated in English answers. This caused most of the language failures.
- **Repeated or malformed rows:** rows shown twice; empty platform fields such as "Gleis ,".
- **Editor notes:** notes left in the driving rules.
- **The wrong "since" time:** a "since" time read from the provider's text, two hours off.

**Performance:**
- Apart from the disruption tool, the slow tools were the two departure boards: `get_train_departures` at p95 5.6 s and `get_departures` at p95 4.4 s.
- `find_poi`, `find_charging_station` and `find_nearby` reached about 2 s at p95; everything else was under about 1.1 s.
- German and English performed alike.

## What happened next

Patch releases 1.8.18 to 1.8.29 addressed these findings, mostly one issue per release. The same 1000 questions were asked again on 2026-10-07: see [[Test round 2026-10-07 v1.8.29]].
