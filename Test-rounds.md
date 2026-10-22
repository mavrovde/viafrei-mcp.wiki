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

## Progress at a glance

Under each round, the chart says which questions it asked. **1000 A** is the set first asked at 1.8.17 and asked again at 1.8.29, and **300 of A** is a part of it. **New** sets are harder by design. **Strict** means wording faults count too. A drop at a new or stricter set measures the harder test, not a worse server.

![Correct and complete answers per round](images/rounds/rounds-correct.svg)

![Major findings per 1000 questions per round](images/rounds/rounds-majors.svg)

![Latency per call, median and p95, per round](images/rounds/rounds-latency.svg)

![Right tool and credit line per round](images/rounds/rounds-routing.svg)

What the four charts show together: serious faults fell from 200 per 1000 questions to 19 at 2.2.14. At 2.3.12 the server's own share fell further, to 13. The bar is higher there only because a smaller model asked, and most of its majors are the asker's. The slowest answers became two and a half to three times faster (p95 4.3 s → 1.4–1.7 s). Over the same rounds, routing and credit stayed near 99–100 %, while the catalogue grew to 22 tools.

## The trend

The 1.8 rounds asked the same 1000 questions, and the 1.9.6 round asked 300 of them, graded the same way. The 1.9.13 round shares 260 questions with 1.9.6. Each bracket gives the earlier round's figure on the same questions:

| Measure | 1.8.17 | 1.8.29 | 1.9.6 (300; 1.8.29 on the same 300) | **1.9.13** (300; 1.9.6 on the same 260) | 1.9.17 (2995 new) | 2.2.14 (1000 new) | 2.3.12 (1000 new, smaller asker) |
|---|---:|---:|---:|---:|---:|---:|---:|
| Right tool | 99.1 % | 99.6 % | 99.7 % (100 %) | **99.0 %** (100 %) | 98.9 % | 98.7 % | 98.6 % |
| Right arguments | 98.1 % | 98.6 % | 99.3 % (98.6 %) | **84.6 %** (99.6 %) | 96.6 % | 99.8 % | 98.7 % |
| Correct and complete answer | 73.9 % | 91.6 % | 96.1 % (90.5 %) | **99.6 %** (97.1 %) | 94.8 % | 82.8 % | 94.1 % |
| Credit line on every answer with data | 99.9 % | 100 % | 100 % (100 %) | **100 %** (100 %) | 100 % | 99.9 % | 99.8 % |
| Answer in the asked language | 94.0 % | 99.8 % | 100 % (99.7 %) | **87.0 %** (100 %) | 99.1 % | 99.4 % | 97.8 % |
| Major findings | 200 | 71 | 12 (27) | **13** (8) | 145 (94 server) | 19 (19 server) | 70 (13 server) |
| Critical findings | 12 | 0 | 0 (0) | **1** (0) | 1 | 1 | 26 (0 server) |
| Latency per call, median / p95 | 394 / 4285 ms | 455 / 3255 ms | 529 / 3571 ms | **447 / 2487 ms** | 413 / 1772 ms | 458 / 1423 ms | 566 / 1665 ms |

In 1.9.13 the arguments and language figures fell because the asking model left out the optional `language` argument on 40 English calls; the server's answers were the most accurate yet. Every 1.9.13 major finding was the asker's, and its one critical finding is a timeout, which earlier rounds counted as major. See [[Test round 2026-10-11 v1.9.13]].

1.9.17 asked 2995 **new** questions, built to stress place lookup (landmarks, street addresses, districts, border points, typos), so its column does not compare with the re-asked sets before it. Its server findings fall into thirteen causes, all planned for 2.0. See [[Test round 2026-10-11 v1.9.17]].

2.2.14 asked 1000 more **new** questions and graded them stricter: a wrong plural, a German word in an English answer or a coverage sentence that contradicts its own list now makes an answer "not correct and complete". That is most of the drop to 82.8 %. The major findings fell from 94 server findings in 2995 questions to 19 in 1000. See [[Test round 2026-10-20 v2.2.14]].

2.3.12 asked 1000 more **new** questions under the same strict grading, and **swapped the models**: a smaller model asked and the most capable one graded. The server's answers rose to 94.1 % correct and complete, with 13 server majors and no server critical finding. The asker's own mistakes rose: 57 majors and 26 critical, almost all a legal note or a credit line left out of the final answer, so the assistant's faithfulness fell to 87.5 %. See [[Test round 2026-10-22 v2.3.12]].

The two earliest rounds measured different things, so only these numbers line up across every round:

| Measure | 0.1.1 | 1.7.0 | 1.8.17 | 1.8.29 | 1.9.6 | 1.9.13 | 1.9.17 | 2.2.14 | 2.3.12 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Right tool, picked blind from the catalogue | – | 99.9 % | 99.1 % | 99.6 % | 99.7 % | 99.0 % | 98.9 % | 98.7 % | 98.6 % |
| Credit line present | 94.0 % | 99.2 % | 99.9 % | 100 % | 100 % | 100 % | 100 % | 99.9 % | 99.8 % |
| Place names that came back "which one do you mean?" | 6.9 % | 4.9 % | – | – | – | – | – | – | – |
| Server errors (5xx) or transport errors | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| Latency per call, median | 149 ms | 332 ms | 394 ms | 455 ms | 529 ms | 447 ms | 413 ms | 458 ms | 566 ms |

Answers have become richer since 0.1.1 (coordinates, the Land, ids for the next question, labelled provider text), and the median latency has grown with them. It is still under half a second.

## How to read these pages

- **Production, from outside.** Every round asked the public endpoint `https://mcp.viafrei.de/mcp` over the internet, from one machine: the 1.7.0 round in the afternoon, the 1.9.6 round on a weekday morning, the 1.9.13 round on a Sunday morning, the 2.2.14 round on a Tuesday morning, the 2.3.12 round on a Thursday morning, the others in the evening or at night.
- **Blind.** In the last four rounds the assistant choosing the tool saw only the question and the public tool catalogue, never the answer key.
- **Graded by assistants.** The 1.8.x and 1.9.6 rounds were graded by the askers themselves against a written key; from 1.9.13 on, a different model grades, and from 2.3.12 on the grader is the more capable model. The askers also counted their own mistakes, so a few findings are about the asking, not the server.
- **Text only.** The graders read the answer text. A detail that exists only in the structured result does not count.
- **Nobody checked the providers.** No price, jam or departure was compared with its provider in real time. Grading judged plausibility: the right place, the right kind of data, a sensible age.

Something wrong in an answer you got? [Report it](https://github.com/mavrovde/viafrei-mcp/issues/new?template=answer.yml); that is how the next round's questions get written.
