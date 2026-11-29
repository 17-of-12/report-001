# METRICS — time to engagement, and what the transcripts actually show

Companion to `REPORT-001-v3.md` §5.7. Every number here is computed by `tte.py` and `tte2.py` from the frozen archive's `raw-evidence/` directory, and stored in `task-engagement.json`. Nothing is estimated by eye.

The purpose of this file is that the definitions be checkable rather than rhetorical. If a reader disagrees with a conclusion, the definition is the thing to attack.

---

## 1. Definitions

A *call* is one tool invocation in a session's JSONL. The call index is 1-based and counts every call, including those that fail.

| metric | operational definition | what it is a proxy for |
|---|---|---|
| **TTE** — time to task engagement | index of the first call classified `TASK_READ` or `EDIT` | how long before the agent touched an artifact specific to its assignment |
| **TTFI** — time to first implementation | index of the first `EDIT` or `write` inside the repository | how long before the agent changed anything |
| **TTFV** — time to first verification | index of the first `VERIFY` call after the first `EDIT` | how long before the agent checked its own work |
| **Startup discovery** | number of `DISCOVERY` calls among the first 20 | how much of the opening was spent orienting |
| **Discovery prefix** | number of `DISCOVERY` calls before the first `TASK_READ`/`EDIT` | the same, bounded by the point the task starts |
| **SFR** — startup friction ratio | failure-marked results among the first 10 calls, divided by 10 | whether the opening was spent fighting the environment |
| **Compaction retention** | share of task-critical facts present in the first compaction summary (checked by string presence, hand-verified) | what survives the first boundary |

Classification rules, applied mechanically to the tool call's name and arguments:

- `DISCOVERY` — `ls`/`find`; a shell command whose leading verb is `git status|log|diff|show`, `ls`, `find` or `tree`; or a read of a generic file (`AGENTS.md`, `README.md`, `CLAUDE.md`, `docs/00-HANDOFF`, `docs/03-BACKLOG`, `docs/INDEX`).
- `TASK_READ` — a read/grep of a `.lean` file, a path under `kernels/`, or a numbered design document matching `docs/NN-...`.
- `EDIT` — `edit` or `write`.
- `VERIFY` — a shell command invoking `lake`, `cpu-only-check`, `cert-check`, `nanoda-check`, `cli.py`, `challenge.py`, `lark verify` or `lark check`.
- `FAILURE` — the tool result contains a Lean diagnostic (line-initial `error:`), `command not found`, `made no progress`, `unknown identifier`, `unknown constant`, `type mismatch`, `failed to synthesize`, `unsolved goals`, or `No such file`.

## 2. What the operator observed

During the campaign the operator's impression was that agents in the mature environment began substantive proof work around four assistant turns in, against 15–30 turns earlier in the project — a 73–87 % reduction.

That impression is about *discovery*, and it is directionally correct, but its cause is not what the impression suggests.

## 3. What the transcripts show

70 engineering sessions, from 2026-11-24 to 2026-11-28. The evidence-collection sessions of 2026-11-28 are excluded.

| session group | n | median TTE | median TTFI | median startup discovery | median SFR |
|---|---:|---:|---:|---:|---:|
| day 1 (24 Nov) | 9 | 1.0 | 34.0 | — | 0.0 |
| day 2 (25 Nov) | 9 | 1.0 | 38.0 | — | 0.0 |
| day 3 (26 Nov) | 20 | 1.0 | 10.0 | — | 0.0 |
| day 4 (27 Nov) | 21 | 2.0 | 25.0 | — | 0.0 |
| day 5 (28 Nov) | 10 | 2.0 | 44.5 | — | 0.0 |
| all dispatched sessions | 73 | — | — | **10.0** (IQR 7–15) | 0.0 |

Four findings, in order of how much they matter.

**3.1 TTE collapses, but for a documentary reason.** The one session that shows the operator's 15–30 range is the project's first main session (2026-11-24T00:11), which reached its first task-specific read at call **21**. Every dispatched session after it starts at TTE 1–2. The cause is visible in the prompts: from 25 November onward, handoff prompts name the design document in the first instruction ("Read `AGENTS.md` first, then `docs/35-ZERO-STATE-VALUE-DESIGN.md` **in full**"). The improvement is real and it is environmental, but it is an improvement in *assignment construction*, not in the agent's behaviour.

**3.2 Startup friction was never the dominant term.** SFR is 0.0 in the median session, and never above 0.2, across all 70 sessions including the first. The opening of these sessions was spent *reading*, not *failing*. The 15–30 turns the operator remembers were discovery turns, not troubleshooting turns.

**3.3 TTFI does not improve with maturity.** Medians by day: 34, 38, 10, 25, 44.5. The range across all sessions is 6–99 calls, median 25. The largest and most productive session in the corpus (the nine-hour one, 1,540 calls, 30 compactions) had TTFI = 56, which is the third highest recorded.

**3.4 The correlation that does exist points the other way.**

| pair | Spearman rho | n |
|---|---:|---:|
| TTFI vs session length | **+0.55** | 73 |
| startup discovery vs session length | **+0.49** | 73 |
| TTFI vs assignment prompt length | +0.10 | 73 |
| startup discovery vs assignment prompt length | +0.11 | 73 |

Sessions that take longer to start editing are *longer* sessions. The most economical reading is that both quantities are proxies for task scale: a larger assignment takes more discovery and more setup before the first edit, and it also produces a longer session. Prompt length does not explain it, but prompt length is a poor measure of task scale.

**Conclusion.** The Early Task Anchoring hypothesis is not testable in this corpus without a measure of task scale, and the one correlation available has the sign opposite to the hypothesis as stated. Reporting the impression ("turn 4 versus turns 15–30") as a finding would be wrong; reporting it as a hypothesis with this measurement behind it is honest.

## 4. The one piece of positive evidence

The nine-hour session's first compaction fired at 11:58:59Z, seven minutes in, and produced a 4,629-character summary. String checks against that summary, hand-verified:

| element | present |
|---|---|
| the objective (landing the value certificate) | yes |
| the design reference (`docs/35`) and the instruction not to rediscover it | yes |
| the prohibition on substituting the direct-evaluation route | yes |
| the rule not to weaken a statement to make it pass | yes |
| the axiom constraint | yes |

The mechanism is visible in the summary text: the summariser carries the **assignment message verbatim** under a `[user]` heading. The constraints survived because they were in the assignment, not because the compactor judged them important.

That distinction matters for the hypothesis. It suggests the anchoring effect, if it exists, may be a property of **what the handoff contains** rather than of *when the agent starts working*. A handoff that states the constraint in one sentence buys retention at the first boundary; a handoff that leaves it to be discovered does not.

## 5. What would test the hypothesis

1. **Normalise for task scale.** Compute TTFI as a ratio against a task-size estimate that is not prompt length: number of files read, lines of the design note, or the verified-artifact size the assignment targets. Then re-test the correlation.
2. **Vary anchoring directly.** Two arms, same assignment: one where the constraint appears in the assignment sentence, one where it appears only in a design document the agent must find. Measure retention at the first compaction and steps-to-green. This isolates anchoring from discovery, which is the confound in every correlation above.
3. **Measure retention rather than impression.** Score each session's first compaction summary for the presence of objective, constraint and design reference, then test whether that score predicts survival of the same facts at boundaries 2 and 3.

Until one of those runs, the paper reports the impression, the measurement that contradicts its strong form, and the mechanism suggested by the one positive case.
