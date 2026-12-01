# BACKLOG — research questions worth carrying, not prerequisites for anything

These are recorded so they are not lost and not re-litigated. **None blocks publication**, none is scheduled, and each names the artifact that would answer it. They are candidates for future technical reports in the 17 of 12 series, to be taken up when an engineering need makes one cheap to answer.

---

## R-1. Does a proof checker surface defects that reports and monitors miss?

**Question.** Across a population of defects, what does each channel catch: agent-reported friction, in-task repair, deterministic instrumentation, and independent verification?

**Why it is open.** Sixteen verified works drive environment improvement from task outcomes, agent self-review, retention metrics, test suites or human observation. None uses proved negatives. We have one instance (`chunk1_assume_bound_refuted`) and no denominator.

**What would answer it.** A defect population of 30–50 known defects with channel attribution. Half the work exists: the project's 36 numbered traps, the 69 friction items, and the gate definitions. Needs a defensible inclusion rule and a blind coder per channel.

**Cost if attempted.** 3–4 days, $0 inference. The judgement call is whether a single-project defect population can ever be representative — it probably cannot, which is why this is a backlog item rather than a plan.

## R-2. Does repair follow declared scope?

**Question.** Agents recovered from stale instructions in 732 trajectories and repaired none of them (reference 8 in `PAPER.md`). Our agent repaired a broken tool whose correctness its assignment depended on. Does scope explain both?

**Why it is open.** Two observations, one hypothesis, no test. It is falsifiable in one afternoon: two arms, same defect, one assignment that mentions the tool's correctness and one that does not.

**What would answer it.** A 2×2 design: defect kind (stale instruction vs broken tool) × scope statement (present or absent), 10 runs per cell, scored on whether the file is modified.

**Cost if attempted.** ~8 h of inference, $0.

## R-3. Message-resident versus file-resident operational facts

**Question.** Is a tactical fact needed twice across a compaction boundary retained better in a file, a structured fact store, or the compactor's own memory, than in the assignment message?

**Why it is open.** Our motivating observation is one boundary crossing; Compact-Bench documents the phenomenon with proper instruments and retention figures (16.0 % / 79.1 % / 15.7 %). The open part is the population: a 27 B local model at a 143 k trigger on proof-checked work.

**What would answer it.** Compact-Bench's paired method, not a bespoke battery. Design already written in `COMPACTION-EXPERIMENT.md`; the fact battery there should be replaced by their instrument.

**Cost if attempted.** 3–4 days wall, ~80 h inference at 4-way parallel, $0.

## R-4. Does the floor file help, and on which task class?

**Question.** Two 2026 studies disagree: context files give no general success gain at >20 % higher cost (ref 9), or give −28.64 % runtime and −16.58 % output tokens (ref 10). Our file grew from 8,853 to 33,146 bytes, and our traps are almost entirely non-standard practice.

**Pre-registered prediction worth testing.** Gain concentrated on tasks requiring the non-standard practices, cost paid on tasks that do not — a two-cell prediction consistent with both studies.

**Cost if attempted.** ~40 h inference, needs the arm apparatus that `EXPERIMENTAL-DESIGN.md` §C already specifies.

## R-5. Prediction-verified ledger

**Question.** If every environmental change carried a prediction and a later verdict, what fraction of them would survive? The harness-engineering literature reports 3 of 7 efficacious in an equivalent setting (ref 2).

**Why it is open for us specifically.** Our 41 ledger rows carry no prediction and no verdict, so we cannot answer this retrospectively for our own work. The absence is the finding.

**Cheap version.** Add `predicted_effect` and `verified_effect` columns to `docs/21` now; the first ten adjudicated items after that date will be a pilot sample at zero cost.

## R-6. Economics per verified outcome

**Question.** What does a verified artifact cost, on this deployment, including hardware and operator time?

**Why it is open.** We report $0 metered and $3.95 study-wide, which is not the denominator anyone needs. A comparable experience report found delegation did not reduce frontier cost per verified outcome (ref 12).

**What would answer it.** Hardware amortisation schedule, measured wall-clock per accepted artifact, and operator turns per artifact — all derivable from existing records except the amortisation assumption, which is a policy choice to be stated, not measured.

---

## Rules for picking one up

1. **An engineering need must exist first.** A question that only serves a paper is not funded.
2. **Pre-register the decision rule before the first run**, computed by script, pasted in the report. `EXPERIMENTAL-DESIGN.md` §0b holds the corrected rules; a CI spanning zero is inconclusive, not a null result.
3. **Publish the null.** Three of the sixteen corrections in `CORRECTIONS-LOG.md` were errors of overstatement, and every one was caught by a reader rather than by us.
4. **Record it here or it did not happen.** A finding that lives only in a transcript is invisible to the next engineer.

**Question (added 2026-12-02).** Can the record a long-horizon agent leaves behind be shown to be *intact* — not
merely present? The report measures friction reporting and compaction survival by reading transcripts; it has no
way to distinguish "this finding was never recorded" from "this finding was recorded and later lost, rewritten or
compacted away".

**Why it is open.** arXiv:2611.23346 (verified against the arXiv API 2026-12-01) proposes state-transfer auditing
for agent harnesses: hash-chained records, context-compaction monitoring, persistent-memory provenance,
least-privilege capabilities and transactional recovery, evaluated across 240 fault-injection trajectories with
microsecond-scale monitoring overhead. Every one of those is a threat this report names in §12 and none is
currently instrumented.

**What would answer it.** A hash-chained append log for the friction ledger, plus a fault-injection arm that
deletes a record, rewrites one, and compacts one away, each of which the log must detect. The cheap half is the
chain; the fault-injection harness is what makes it a measurement.

**Cost if attempted.** 1-2 days, $0 inference. Ordering constraint: this is only worth doing once the friction
ledger itself is stable, so it follows the defect-population item above rather than running beside it.
