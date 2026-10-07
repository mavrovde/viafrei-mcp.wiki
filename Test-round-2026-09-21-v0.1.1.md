# Test round 2026-09-21: v0.1.1

The first large round: **1266 questions** to the production server, then at version 0.1.1. ← [[Test rounds]]

## Method

- Each question was a natural sentence written for a fictional persona: a commuter, a lorry driver, a tourist, an EV driver.
- Each question was mapped **by hand** to the tool call an assistant would make. There was no model in the loop. This round therefore judged the **answers**, not how a model chooses tools.
- **Fuel** was kept to 15 questions in 15 towns, because the price provider's terms rule out anything resembling a sweep. The two Deutsche Bahn tools were paced at about two calls a second.
- **40 questions were deliberately absurd:** Atlantis, Wakanda, the Moon, the A9999, −20 kW, a point in the mid-Atlantic. The test was whether the answer stayed honest instead of inventing something.

## Headline

| | |
|---|---|
| Questions asked | 1266 |
| Answered as expected | **1227 (96.9 %)** |
| Transport errors, non-200 responses | **0** |
| Latency median / p95 / p99 | **149 / 2403 / 5214 ms** |
| Slowest single answer | 9739 ms |
| Answers carrying a credit line | **94.0 %** |

## What it found

**Place names were the weak point.**
- 84 of the 1226 real questions (6.9 %) came back "ambiguous". These were plain city names such as Essen, Hannover, Mannheim, Chemnitz and Mainz.
- Often the candidates repeated the same name: "1. Essen 2. Essen 3. Essen". An assistant cannot choose between those.
- Common spellings failed too: "Koeln" offered five hamlets instead of Köln.

**A quiet motorway looked like a broken feed.** A motorway with no reports in the last 30 minutes was answered as "data not current, ingestion may be disrupted". That path also cost up to 9.7 s. All 15 slowest answers were motorway questions that found no current reports.

**Coverage gaps:**
- Parking was motorway-only: 42 % of parking questions found nothing of the kind asked for in town.
- Fuel prices were held mainly for Berlin: 12 of 16 fuel questions found no price within 25 km.

**Honest under nonsense:**
- Most fictional places were refused or offered as a choice. Two were silently matched to a similar-sounding real town and answered for it.
- Impossible arguments were refused with the allowed range in the message: 1000 roadworks, −20 kW, a 100 km radius, French.

**Language:** no defect was confirmed. English answers keep German words where a driver will see them on a sign (*Sperrung*, *Umweltplakette*), and quote provider text as published.

## What happened next

The duplicate candidates, the "Koeln" spelling, the quiet-motorway message and its latency were fixed in the next releases. A related form of duplicate candidates (a town plus its own district) came back in 1.7.0 and was fixed in 1.8. The parking and fuel gaps were worked on through 1.7 and 1.8; see [[Test round 2026-10-07 v1.8.29]] for where they stand.
