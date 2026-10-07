# Test round 2026-10-04: v1.7.0, the pre-live check

**3000 questions**, plus robustness, protocol and load probes, against the production server at version 1.7.0, before the public beta. ← [[Test rounds]]

## Method

- **The questions:** 3000 unique questions built from about 400 phrasings and real German places:
  - cities, towns and villages, plus names that exist several times over;
  - 49 motorways and 10 federal roads, stations, stops, landmarks, addresses and coordinates;
  - German and English, plus 90 phrased in Russian, Turkish, Ukrainian, Bulgarian and Romanian;
  - typos, ALL CAPS, emoji and very long preambles;
  - 54 out-of-scope or hostile items, where calling no tool is the right answer.
- **The pickers:** four blind assistants, each with only the public tool catalogue and 750 questions, chose a tool and arguments, or no tool.
- **Execution:** what they chose was run against production, 2869 calls in all. The two tools that change state (`watch_situation`, `stop_watch`) were not executed.
- **Provider pacing:** the tools that reach a live provider ran in a single lane, at least 2.5 s apart. Fuel was limited to 20 large cities.
- **Extra probes:** about 120 robustness and protocol probes, a 41-minute idle canary and a short concurrency ramp.

**Limits of this round:**
- One author wrote both the questions and the expected tools, so the 99.9 % routing figure is an upper bound.
- Answers were judged on structure and plausibility, not against the providers.
- It was a quiet weather day: no warning was in force in 147 calls, so warning texts were not exercised.

## Headline

| | |
|---|---|
| Blind routing agreement (tool) | **2996 / 3000 = 99.9 %**, every tool at 100 % |
| Arguments kept (place, road, station, topic) | 99.1 % |
| Non-200 responses, transport errors, timeouts | **0 / 0 / 0** |
| Useful answers (real content, or a correct "nothing") | **81.8 %** |
| Credit line on answers | **99.2 %** (the 23 without were all error texts) |
| Latency p50 / p95 / p99 / max | **332 / 1060 / 3925 / 10367 ms** |

## What it found

**The verdict at the time:** the server works as designed and fails safely, but **it was not ready for live**:
- **Local departures were not available.** All 124 `get_departures` calls answered that the timetable was not yet loaded on the server. The message was honest ("that does NOT mean nothing runs there"), but the tool answered nothing.
- **Periodic slowdowns.** From time to time, every database-backed answer slowed to several seconds for a short while, even with no load. Cached answers stayed fast.

**Should fix:**
- **Some unusual inputs were expensive.** A few ran to the server's 10 s time limit before failing, and the endpoint had no rate limit. Since then, inputs are length-capped, coordinates outside Germany are refused at once, and a per-IP rate limit is in place.
- **The place resolver asked too often.** 4.9 % of answers asked "which one do you mean?". In 122 of those 142 the candidates were the same town twice, the town and its district.
- **Silent wrong places.**
  - Fictional or foreign names were sometimes matched to a similar German town. The worst case was a weather answer saying "no warning" for the wrong town.
  - Roads that do not exist (A0, B0) answered "no closures".
- **Berlin Hbf.** Train departures for Berlin Hbf failed every time, with a message saying the outage was temporary.

**Coverage, known:** fuel prices were missing in Düsseldorf, Bochum and Bonn, and parking had the same shape. Both were honest about it.

**What worked well:**
- **Motorway tools:** every call answered, with a median of about 140 ms.
- **Routing:** the descriptions alone routed correctly, confusable pairs included.
- **Safety:** hostile strings stayed inert. SQL fragments, script tags, path traversal and prompt-injection text were echoed as quoted text and never executed.
- **Validation:** bad arguments got a clean error naming the allowed values.
- **Origins:** a hostile `Origin` header was refused.
- **Burst capacity:** a short burst at a high request rate, with no errors.
- **Other languages:** Russian, Turkish, Ukrainian, Bulgarian and Romanian questions had the same outcome mix as German and English. Answers come back in German or English only.

## What happened next

- **Fixed before or during 1.8:** the timetable loaded and `get_departures` answers; Berlin Hbf departures; the duplicate candidates; unknown roads. Input length caps, a Germany bounds check and a per-IP rate limit protect the endpoint. The periodic slowdowns were worked on in 1.7.x (database memory and connection tuning).
- **Still open at 1.8.29:** some place-name edge cases, and fuel coverage, which is the largest open item. See [[Test round 2026-10-07 v1.8.29]].
