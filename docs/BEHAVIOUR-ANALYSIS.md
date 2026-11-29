# BEHAVIOUR-ANALYSIS — six questions about agent behaviour, answered from the frozen corpus

**Method.** Every number is computed from the 76 session transcripts in `raw-evidence/` by scripts shipped in the package (`tte.py`, `tte2.py`, plus the analyses below, reproducible from `behaviour.json`). Sessions from the evidence-collection window of 2026-11-28 are excluded from engineering figures.

**Today's question set** comes from an external review that asked whether agents start sooner, repeat less, endure longer, anchor better, benefit from earlier reports, retain mathematical strategy through compaction, and what restarting them costs.

Three of the seven have real answers. Four have partial answers, and one has none. They are labelled.

---

## Q1. Are agents starting productive work sooner? — **partial: yes for discovery, no for implementation**

Answered in `METRICS.md`. Time to first task-specific read fell from 21 calls to 1–2, for a documentary reason: handoff prompts began naming the design document. Time to first implementation did not fall (medians 34, 38, 10, 25, 44.5 calls by day; range 6–99).

## Q2. Are agents repeating less work? — **no; the measured rate rises**

Re-read rate: the share of file reads that are of a path already read earlier in the same session.

| window | sessions | re-reads | share of reads |
|---|---:|---:|---:|
| 24–25 November (immature environment) | 19 | — | **13.9 %** |
| 27–28 November (mature environment) | 31 | — | **44.0 %** |

Within-session re-reading more than tripled. This does not in itself mean agents wasted more effort: the later sessions were longer and handled larger assignments, and re-reading a file after a compaction is often the correct move. But the claim "a mature environment means agents repeat less work" is **not supported**, and on this measure the direction is opposite.

## Q3. Does environmental maturity affect endurance? — **untestable as posed; the available correlation inverts**

Session length rises over the window (median calls 44 → 83), but so does assignment size. Two proxies for "started smoothly" correlate *positively* with session length: first-edit latency rho = +0.55, startup discovery rho = +0.49 (n = 73). Without a task-scale measure the question cannot be separated from "bigger tasks are bigger". See `METRICS.md` §3.

## Q4. Does early task engagement improve anchoring? — **one positive case, no test**

The nine-hour session's first compaction, seven minutes in, preserved the objective, the design reference, the prohibition on substituting the route that times out, the rule against weakening statements, and the axiom constraint. The mechanism is visible in the summary text: it carries the assignment message verbatim. So the anchoring observed is a property of **what the handoff contained**, not of when work began. `METRICS.md` §4.

## Q5. Do agents benefit from previous friction reports? — **thin but consistent evidence, n too small for a rate**

The cleanest available test is a defect with a datable fix and a signature that recurs if unfixed. Two qualify.

| defect | signature | occurrences before the fix | after |
|---|---|---:|---:|
| Lean toolchain not on `PATH` | `lake: command not found` | 1 session (25 Nov) | **0** |
| `lean` not on `PATH` | `lean: command not found` | 1 session (24 Nov) | **0** |

And the documented trap, measured as executed commands rather than mentions:

| behaviour | occurrences |
|---|---:|
| an executed unbounded `find /` (the corpus contains ten textual mentions; these count only commands actually run) | **1**, on 27 November |

That single 27 November invocation is the honest problem with the friction story: the trap for it was already in the floor file, documented from an earlier incident, and the agent ran it anyway. Documentation prevented recurrence in 69 sessions and failed in one.

Two further signatures were measured and **discarded as contaminated**: `AUDIT FAIL` and fixture-stamp strings appear in 22 and 5 sessions respectively, but most of those hits come from agents *grepping the source that defines those strings*, not from the check firing. A signature that a `grep` can trigger is not a signature.

**Verdict.** The evidence is consistent with fixes sticking. At this sample size it is equally consistent with the defects being rare. It does not support a rate.

## Q6. Is mathematical reasoning retained across compaction? — **suggestive, n = 8**

Eight sessions compacted at least twice. Test: does the compaction summary name the session's mathematical target (theorem, module, or kernel name) at the first and last boundary?

| session start | compactions | target named in first | in last |
|---|---:|---|---|
| 24 Nov (main session) | 3 | yes | **no** |
| 25 Nov | 2 | no | no |
| 25 Nov | 2 | no | no |
| 26 Nov | 2 | no | no |
| 27 Nov | 2 | yes | yes |
| 28 Nov 03:36 | 4 | yes | yes |
| 28 Nov 10:48 | 5 | yes | yes |
| 28 Nov 11:51 (nine-hour) | 30 | yes | yes |

Four of the four late sessions keep the target through every boundary; the four early ones keep it in one case and lose it in that case by the final summary. That is the pattern the anchoring hypothesis predicts, and with n = 8, differing tasks and no control it is a **suggestion, not a test**. It is worth reporting because it points at a measurable variable — whether the summary names the target — that a future study can score automatically.

## Q7. What does restarting agents cost? — **measurable, and smaller than it looks**

Sessions that produced no edit and no verification: **24 of 70 (34 %), consuming 950 of 6,701 tool calls (14 %)**.

The important correction is to *why*. Inspection of the assignment prompts shows **20 of 68 dispatched sessions (29 %) were read-only by instruction** — reviews, audits and investigations where producing no artifact is the correct outcome. The "no artifact" population is therefore mostly deliberate, not wasted.

What remains after that correction is small: four sessions that were expected to produce changes and did not. **Restart cost, in the sense of abandoned work, is not a significant term in this corpus.** The cost that does exist is the 14 % of tool calls spent in read-only investigation, which is a deliberate investment rather than a loss.

---

## What this changes in the report

| claim | before | after |
|---|---|---|
| agents repeat less work as the environment matures | implied | **contradicted**: re-read share rose from 13.9 % to 44.0 % |
| friction fixes prevent recurrence | asserted | **consistent, n too small**: two defects with one pre-fix occurrence each and none after |
| documented traps prevent recurrence | assumed | **mostly**: one executed violation in 69 subsequent sessions |
| restarting agents is expensive | assumed | **not in this corpus**: 29 % of dispatches were read-only by design; four genuine non-producers |
| mathematical strategy survives compaction | anecdote | **suggestive**: target named at every boundary in 4 of 4 late sessions, 1 of 4 early |

## Friction

**Unclear directions.** "Does environmental maturity affect endurance?" does not say what endurance means; session length, verified completion and artifact production are three different measures and they do not agree. I used session length because it is the only one measurable for every session.

**Surprising defaults.** Signature-based defect counting over transcripts is contaminated by grep: a session that greps the source where a message is defined registers as having triggered it. Two of four candidate signatures had to be discarded for this reason.

**Missing tooling.** There is no per-session "purpose" field in the session store. Separating read-only dispatches from failed ones required matching prompt text, which is a heuristic. A `dispatch_kind` field written by the dispatcher would make Q7 exact.
