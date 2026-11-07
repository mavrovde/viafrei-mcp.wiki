# Test rounds

Before and during the beta we ask the **production** server large batches of real questions, the way people ask an assistant, and read every answer. These pages publish what those rounds found, including what went wrong.

| Round | Server | Questions | How it was asked | What it judged |
|---|---|---:|---|---|
| [[Test round 2026-09-21 v0.1.1]] | 0.1.1 | 1266 | Each question mapped by hand to a tool call; no model in the loop | Whether each answer was what the question needed, plus latency |
| [[Test round 2026-10-04 v1.7.0]] | 1.7.0 | 3000 | Four blind assistants picked tools from the catalogue alone; then robustness, protocol and load probes | Routing, answer structure and plausibility, robustness, performance |
| [[Test round 2026-10-06 v1.8.17]] | 1.8.17 | 1000 | Ten blind assistants asked, German and English, in random order | Right tool, right arguments, a correct and complete answer, credit line, language |
| [[Test round 2026-10-07 v1.8.29]] | 1.8.29 | 1000 | **The same 1000 questions again**, same order, same answer key | The same measures, so the two rounds compare directly |
| [[Test round 2026-10-09 v1.9.6]] | 1.9.6 | 300 | A fast round: 300 of those 1000 questions, three blind assistants, random order | The same measures, compared question by question with 1.8.29 |
| [[Test round 2026-10-11 v1.9.13]] | 1.9.13 | 300 | One model asked, a different model graded; 260 questions shared with 1.9.6, fuel left out | The same measures, plus whether the assistant's final answer was faithful to the server's |
| [[Test round 2026-10-11 v1.9.17]] | 1.9.17 | 2995 | 2995 new questions, generated at random over every tool and all 16 Länder; ten askers and graders in parallel, fuel left out | The same measures, plus who caused each defect: the server, the asker or the key |
| [[Test round 2026-10-20 v2.2.14]] | 2.2.14 | 1000 | 1000 new questions over all 22 tools and random places; five askers, a different model grading each batch, fuel left out | The same measures, graded stricter: wording, plurals, coverage sentences and relative dates count |
| [[Test round 2026-10-22 v2.3.12]] | 2.3.12 | 1000 | 1000 new questions; **a smaller model asked, the most capable one graded**; five askers, fuel left out | The same strict measures |
| [[Test round 2026-11-05 v2.5.14]] | 2.5.14 | 1000 | 1000 new questions over 22 tools; a smaller model asked, the most capable one graded; **ten askers in parallel**, fuel left out | The same measures, graded strictest yet; plus the share of answers with no major finding |
| [[Test round 2026-11-06 v2.5.17]] | 2.5.17 | 100 | 100 new questions; **one blind asker**, so latency compares with the pre-2.5.14 rounds; same strict grading, fuel left out | The same measures |

## Progress at a glance

Under each round, the chart says which questions it asked. **1000 A** is the set first asked at 1.8.17 and asked again at 1.8.29, and **300 of A** is a part of it. **New** sets are harder by design. **Strict** means wording faults count too. A drop at a new or stricter set measures the harder test, not a worse server.

![Correct and complete answers per round](images/rounds/rounds-correct.svg)

![Major findings per 1000 questions per round](images/rounds/rounds-majors.svg)

![Latency per call, median and p95, per round](images/rounds/rounds-latency.svg)

![Right tool and credit line per round](images/rounds/rounds-routing.svg)

What the four charts show together: serious faults fell from 200 per 1000 questions to 19 at 2.2.14. At 2.3.12 the server's own share fell further, to 13. The bar is higher there only because a smaller model asked, and most of its majors are the asker's. The slowest answers became two and a half to three times faster (p95 4.3 s → 1.4–1.7 s). Over the same rounds, routing and credit stayed near 99–100 %, while the catalogue grew to 22 tools. At 2.5.14 the strictest grading yet, and ten askers at once, pull the correct share down to 52.1 % and push p95 up to 3.6 s; four in five server answers have no major finding, and routing and credit hold at 99 %. 2.5.17, asked with a single blind asker at 1/10th the size, lands back near 2.3.12 on every measure, which is what a fewer-askers round should do if the 2.5.14 dip was mostly about scale and grading, not a regression.

## The trend

The 1.8 rounds asked the same 1000 questions, and the 1.9.6 round asked 300 of them, graded the same way. The 1.9.13 round shares 260 questions with 1.9.6. Each bracket gives the earlier round's figure on the same questions:

| Measure | 1.8.17 | 1.8.29 | 1.9.6 (300; 1.8.29 on the same 300) | **1.9.13** (300; 1.9.6 on the same 260) | 1.9.17 (2995 new) | 2.2.14 (1000 new) | 2.3.12 (1000 new, smaller asker) | 2.5.14 (1000 new, strictest) | 2.5.17 (100 new, one asker) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Right tool | 99.1 % | 99.6 % | 99.7 % (100 %) | **99.0 %** (100 %) | 98.9 % | 98.7 % | 98.6 % | 99.0 % | 100 % |
| Right arguments | 98.1 % | 98.6 % | 99.3 % (98.6 %) | **84.6 %** (99.6 %) | 96.6 % | 99.8 % | 98.7 % | 98.0 % | 96.0 % |
| Correct and complete answer | 73.9 % | 91.6 % | 96.1 % (90.5 %) | **99.6 %** (97.1 %) | 94.8 % | 82.8 % | 94.1 % | 52.1 % (80.7 % with no major finding) | 92.7 % (93.0 % with no major finding) |
| Credit line on every answer with data | 99.9 % | 100 % | 100 % (100 %) | **100 %** (100 %) | 100 % | 99.9 % | 99.8 % | 99.5 % | 96.7 % |
| Answer in the asked language | 94.0 % | 99.8 % | 100 % (99.7 %) | **87.0 %** (100 %) | 99.1 % | 99.4 % | 97.8 % | 97.9 % | 100 % |
| Major findings | 200 | 71 | 12 (27) | **13** (8) | 145 (94 server) | 19 (19 server) | 70 (13 server) | 369 (195 server) | 10 (7 server) |
| Critical findings | 12 | 0 | 0 (0) | **1** (0) | 1 | 1 | 26 (0 server) | 39 (0 server) | 2 (0 server) |
| Latency per call, median / p95 | 394 / 4285 ms | 455 / 3255 ms | 529 / 3571 ms | **447 / 2487 ms** | 413 / 1772 ms | 458 / 1423 ms | 566 / 1665 ms | 930 / 3601 ms (ten askers at once) | 848 / 2927 ms (one asker) |

In 1.9.13 the arguments and language figures fell because the asking model left out the optional `language` argument on 40 English calls; the server's answers were the most accurate yet. Every 1.9.13 major finding was the asker's, and its one critical finding is a timeout, which earlier rounds counted as major. See [[Test round 2026-10-11 v1.9.13]].

1.9.17 asked 2995 **new** questions, built to stress place lookup (landmarks, street addresses, districts, border points, typos), so its column does not compare with the re-asked sets before it. Its server findings fall into thirteen causes, all planned for 2.0. See [[Test round 2026-10-11 v1.9.17]].

2.2.14 asked 1000 more **new** questions and graded them stricter: a wrong plural, a German word in an English answer or a coverage sentence that contradicts its own list now makes an answer "not correct and complete". That is most of the drop to 82.8 %. The major findings fell from 94 server findings in 2995 questions to 19 in 1000. See [[Test round 2026-10-20 v2.2.14]].

2.3.12 asked 1000 more **new** questions under the same strict grading, and **swapped the models**: a smaller model asked and the most capable one graded. The server's answers rose to 94.1 % correct and complete, with 13 server majors and no server critical finding. The asker's own mistakes rose: 57 majors and 26 critical, almost all a legal note or a credit line left out of the final answer, so the assistant's faithfulness fell to 87.5 %. See [[Test round 2026-10-22 v2.3.12]].

2.5.14 asked 1000 more **new** questions, with ten askers in parallel, and was graded the strictest yet: every grader counted every small fault, such as a date with no year, a raw label or a duplicate entry. That is most of the fall to 52.1 % correct and complete; 80.7 % of the server's answers have no major finding. The server's majors rose to 195, mostly from a few causes in four tools: speed cameras that answer "none" without naming a source, road answers that give an all-clear for a road that does not pass the town or list phases that have ended, and station pages whose step-free claim the lift data does not back. There is again no server critical finding, and watches now work across calls. See [[Test round 2026-11-05 v2.5.14]].

2.5.17 asked 100 **new** questions with a single asker, as planned after 2.5.14, so its latency sits back near the pre-2.5.14 rounds (848 / 2927 ms) instead of the parallel-askers figure. Under the same strict grading the server's answers rose back to 92.7 % correct and complete (93.0 % with no major finding) — close to 2.3.12's level. The road-not-near-town cause from 2.5.14 reproduced again (4 of 6 town-level `check_road_status` calls), and a new cause turned up: `get_train_departures` with a future time and an ICE/IC filter fails at three major hubs (Kassel-Wilhelmshöhe, Magdeburg Hbf, Berlin Hbf) that answer normally for "now". No server critical finding; both critical findings are the asker's, dropping a frost warning's binding winter-tyre note. See [[Test round 2026-11-06 v2.5.17]].

The two earliest rounds measured different things, so only these numbers line up across every round:

| Measure | 0.1.1 | 1.7.0 | 1.8.17 | 1.8.29 | 1.9.6 | 1.9.13 | 1.9.17 | 2.2.14 | 2.3.12 | 2.5.14 | 2.5.17 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Right tool, picked blind from the catalogue | – | 99.9 % | 99.1 % | 99.6 % | 99.7 % | 99.0 % | 98.9 % | 98.7 % | 98.6 % | 99.0 % | 100 % |
| Credit line present | 94.0 % | 99.2 % | 99.9 % | 100 % | 100 % | 100 % | 100 % | 99.9 % | 99.8 % | 99.5 % | 96.7 % |
| Place names that came back "which one do you mean?" | 6.9 % | 4.9 % | – | – | – | – | – | – | – | – | – |
| Server errors (5xx) or transport errors | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| Latency per call, median | 149 ms | 332 ms | 394 ms | 455 ms | 529 ms | 447 ms | 413 ms | 458 ms | 566 ms | 930 ms | 848 ms |

Answers have become richer since 0.1.1 (coordinates, the Land, ids for the next question, labelled provider text), and the median latency has grown with them. It is still under half a second.

## Spot check: 2026-11-06, v2.5.16

Not a round — ten questions, asked and judged directly over MCP against the public endpoint, no separate asker or grader model, to see whether the main 2.5.14 causes were still there two point releases later. Too small to add to the charts or the trend tables above.

| # | Question | Tool | Verdict |
|---|---|---|---|
| 1 | *(de)* Ist die A8 zwischen München und Salzburg frei oder gibt es Stau? | check_autobahn_traffic | Correct and complete |
| 2 | *(en)* What weather warnings are in effect for Dresden right now? | check_weather_warnings | Correct and complete |
| 3 | *(de)* Wann fährt der nächste ICE vom Kölner Hauptbahnhof ab? | get_train_departures | Correct and complete — no ICE in the next-60-min board shown, but none was due; a later board would have one |
| 4 | *(en)* Find parking near Nuremberg Castle | find_parking | Correct and complete |
| 5 | *(de)* Gibt es Blitzer in Freiburg? | find_speed_cameras | **Major** — "none" names only the place gazetteer, no enforcement register |
| 6 | *(en)* Are there any roadworks planned on the A4 this month? | find_roadworks_ahead | Correct and complete |
| 7 | *(de)* Wo finde ich eine Ladestation in Leipzig, die gerade frei ist? | find_charging_station | Correct and complete |
| 8 | *(en)* Is the B27 near Tübingen open right now? | check_road_status | **Major** — of 6 items returned, 4 sit 30–100 km away (Bietigheim-Bissingen, two in Stuttgart, one near Mosbach); only 1 is actually near Tübingen |
| 9 | *(de)* Was gibt es am Bahnhof Essen Hauptbahnhof? | describe_station | Correct and complete |
| 10 | *(en)* What's around the Cologne Cathedral? | find_nearby | Correct and complete |

8 of 10 correct and complete; the 2 majors are the same two causes named in [[Test round 2026-11-05 v2.5.14]] — a "none" that names no source, and a road answer that is not filtered to the named place — so at v2.5.16 neither has yet been fixed. All 10 calls answered HTTP 200, no transport errors, no HTTP 429 (one asker at a time). Median latency 1.9 s, slowest 9.1 s (parking near Nuremberg).

## How to read these pages

- **Production, from outside.** Every round asked the public endpoint `https://mcp.viafrei.de/mcp` over the internet, from one machine: the 1.7.0 round in the afternoon, the 1.9.6 round on a weekday morning, the 1.9.13 round on a Sunday morning, the 2.2.14 round on a Tuesday morning, the 2.3.12 round on a Thursday morning, the 2.5.14 round on a Thursday evening, the others in the evening or at night.
- **Blind.** In the last four rounds the assistant choosing the tool saw only the question and the public tool catalogue, never the answer key.
- **Graded by assistants.** The 1.8.x and 1.9.6 rounds were graded by the askers themselves against a written key; from 1.9.13 on, a different model grades, and from 2.3.12 on the grader is the more capable model.
- **Many askers at once.** The 2.5.14 round ran ten askers in parallel. The server's rate limit answered some early calls with HTTP 429; the recording client was slowed and those 49 questions were asked again, so no graded answer was rate-limited. The askers also counted their own mistakes, so a few findings are about the asking, not the server.
- **Text only.** The graders read the answer text. A detail that exists only in the structured result does not count.
- **Nobody checked the providers.** No price, jam or departure was compared with its provider in real time. Grading judged plausibility: the right place, the right kind of data, a sensible age.

Something wrong in an answer you got? [Report it](https://github.com/mavrovde/viafrei-mcp/issues/new?template=answer.yml); that is how the next round's questions get written.
