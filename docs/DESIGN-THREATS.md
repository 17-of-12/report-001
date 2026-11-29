# DESIGN-THREATS — nine validity questions, answered against what exists

Written in response to a methodological review that asked whether the environment comparison survives contamination, reproducibility, generalisation, regression, persistence, cost accounting, attribution, security and negative-result handling. Each row says what already holds, what is missing, and what it costs to fix. **Nothing here has been executed**; this is the specification that must be satisfied before Experiment C (or its replacement) is run.

---

## 1. Contamination — can a baseline run inherit improvements?

**Threat.** Arm A (early environment) is meant to be ignorant of what arm B knows. If both arms share a filesystem, a model server, or a session store, arm A can read arm B's artifacts or benefit from a warm cache; worse, an agent in arm A can *write* an improvement that arm B then inherits mid-window.

**What holds.** Arms are `git archive` sandboxes with a distinct `PI_CODING_AGENT_DIR`, one orphan commit each, and a write-allow limited to `$SB/work/`. The tree is immutable from arm A's perspective: nothing outside `work/` is writable, so an arm cannot modify another arm's environment.

**What is missing.**
- The verifier tree `tmp/lark` is **bind-mounted read-only and shared** (4.1 GB × N is not affordable). Read-only prevents write contamination but *not* read contamination: arm A can read the same verifier state as arm B. For the environment question that is correct (it is not the variable under test) but it must be stated, and it already caused one task to be rejected (§5 of `EXPERIMENT-C-REVIEW.md`).
- The **model server is shared** with other work on [host]. Prompt-cache state crosses arms. A one-line control: record `cached_tokens` per run and report it; a run with a suspiciously high cache hit against a foreign prefix is re-run.
- **Session store.** Arms write to `<root>/.sessions`, not the shared store — verified. Add a preflight that refuses if `~/.pi/agent/sessions` mtime changes during a window.

**Cost.** Preflight + two assertions: ~1 h of work, no run cost.

---

## 2. Reproducibility — can each environment be restored from an immutable snapshot?

**Threat.** A window that cannot be reconstructed is an anecdote.

**What holds.** Both arms are identified by commit (`72769d4`, `d8dda4c`), materialised by `git archive`, and hashed after materialisation. The `AGENTS.md` bytes that constitute the treatment are recorded (8,853 vs 33,146) and the per-arm agent directory is a copy, never a symlink to live config.

**What is missing.** Reproducing a *run* needs more than a tree: model id, thinking level, resolved compaction thresholds, tool allowlist, and the exact prompt must be recorded per run. `run_arm.py` writes `arm_commit`, `tree`, `budget`, `ts` and the verify output; it does **not** yet write model/thinking/thresholds. That is the `run.json` manifest already specified in `EXPERIMENTAL-DESIGN.md` §Minimum instrumentation and not yet implemented.

**Cost.** ~2 h. Must be done before the run, because adding it afterwards makes the first results unreproducible.

---

## 3. Generalisation — do improvements help unrelated assignments?

**This is the strongest single requirement in the review, and the design is currently weakest here.**

**Threat.** If the mature environment only helps with the tasks whose obstacles it was built from, the claim collapses to "documentation about X helps with X", which is trivially true and uninteresting.

**What holds.** Experiment B uses a train/hold-out split: friction is harvested on six tasks and scored on twelve *different files of the same archetype*. Contamination is checked by grepping the fold for hold-out filenames.

**What is missing.** A **cross-archetype** test: the mature environment must help with a task class that contributed no friction item at all. Concretely, three disjoint families are available in this project:
- (a) provenance/citation lookup — what most friction items were about;
- (b) mechanical repair (build fix, intake admission) — some items;
- (c) **measurement-protocol compliance** (e.g. "state the pre-registered statistic and the floor before measuring") — **no friction item covers this**, because agents never asked for it.

If the mature environment helps (c) as much as (a), the effect is environmental. If it only helps (a), it is a lookup table. **Add (c) as a third task family in arm-comparison C, and pre-register the hypothesis that the effect is smaller on (c) than on (a).** A result showing uniform improvement would be more surprising than one showing a gradient, and both are publishable; a design that cannot distinguish them is not.

**Cost.** Two extra tasks × 20 pairs ≈ +4 h of run time.

---

## 4. Regression — can an improvement hurt another class of task?

**Threat.** A trap added for one failure mode can steer an agent away from a legitimate approach in another. The project has one candidate: `AGENTS.md` forbids `find /` outright, which on a machine with a correct `locate` index would be an over-broad rule.

**What holds.** Nothing measured. This is an open threat with no evidence either way.

**What to add.** A **cost** task: a search that `find /path -maxdepth 2` would solve in one call. Measure whether arm B (which forbids it) takes more tool calls than arm A (which does not). If the mature environment is slower on any task, publish that — a capability-amplification claim with a measured regressions column is far more credible than one without.

**Cost.** One task, same 20 pairs. ~1.5 h.

---

## 5. Persistence — do improvements survive compaction and new sessions?

**Threat.** An improvement that lives in a context window is not an improvement.

**What holds.** Every change in the ledger is a file: a script, a trap, a gate, a doc. Files survive compaction by construction, and the 31-compaction session shows a file-resident environment surviving 9 hours of context collapse. **The motivating observation, restated precisely** (it was overstated in the first draft of this document, and the transcript contradicts the overstatement): the absolute toolchain path was established at 15:06:31 and in use at 15:06:38 and 15:06:42; compaction 13 fired at 15:17:01.915; the bare `lake` invocation returned at 15:17:56 and again at 15:18:00; the path was re-derived at 15:18:09. That is **one boundary, two failed calls, 68 seconds of recovery** — not three independent losses across three boundaries. It is still a clean single-boundary loss event: a fix live for 11 minutes, demonstrably in use 19 seconds before the boundary, absent 55 seconds after it.

Two further corrections of the same kind, since a reviewer will check: the recovery was cheap **because a cheap probe existed** (`which lake`, 15:18:00), which is itself a finding about recovery cost rather than recall; and "36 traps never lost" is **not supportable** — `AGENTS.md` was referenced 202 times in the session, so file-resident facts were *re-read*, and a fact that is re-read cannot be observed to be lost. The honest statement is: no evidence of trap loss, and no measurement either. The asymmetry (goal and plan retained, small environmental facts not) is real and is documented 29 times over; its magnitude is one event.

**What to probe.** The one-line-fact case is the counter-example worth measuring: **message-resident** knowledge does not survive; **file-resident** knowledge does. That is a testable claim about compaction policy, and it is the cleanest possible experiment for the long-horizon paper: same model, same task, one arm with the critical fact in the prompt, one with it in `AGENTS.md`.

**Cost.** Cheap: one fact, one task, 20 pairs. It could be the second experiment rather than the fifth.

---

## 6. Improvement cost — what does an improvement cost to produce?

**Threat.** "Capability amplification" is meaningless if each improvement costs more than it saves.

**What holds.** Nothing aggregated. `docs/21` records the change, not the cost.

**What to add.** A cost column per improvement: the dispatch that produced it (turns, tokens), the commit's authoring time, and the verification time (the gate run). Most of this is already in the transcript; it needs a script, not a run. Then state the break-even: an improvement is worth keeping if its authoring cost is amortised over subsequent uses at a measured saving.

**Cost.** ~3 h of extraction over the frozen corpus; no new inference.

---

## 7. Attribution — explicit, emergent, instrumented, or human?

**Threat.** "Agents improved their environment" is a claim about a mechanism; without attribution, every change looks the same.

**What holds.** A four-way taxonomy exists (`EMERGENT-VS-EXPLICIT.md`), and 16 of 34 friction reports are traceable to a change.

**What is missing.** A **join key**. `docs/21` rows carry a dispatch label, not an event id, so 18 of 34 reports cannot be matched to a change without hand-mapping. Fix: add a `dispatch_id` column, and require it in the report template. Retrospectively, the mapping can be reconstructed from commit timestamps within ±10 minutes — which is what was done for the 16, and it is why they are 16 and not 34.

**Cost.** Template change: minutes. Retrospective reconstruction: 3–4 h, with a stated confidence per row.

---

## 8. Security — can tool modification introduce vulnerabilities?

**Threat.** An agent that repairs its own tooling can also weaken it. The project's own analysis (`CASE-STUDY.md` §10) found the gap: `Challenge.lean` is not hash-pinned, so an agent could weaken a theorem *and* update the challenge consistently, and the comparator would still pass.

**What holds.** Four mechanisms that do resist this: the axiom allowlist at build time; nanoda re-check with a mandatory sabotage control that must fail; the patch-completeness check (5 needles, ≥15 files); and the ledger hash check. The AxiomAudit's own comment concedes the gap: a theorem trusted but unlisted is not audited.

**What to add, before any experiment that lets an agent edit tooling:**
- hash-pin `Challenge.lean` and refuse a run where it changed without a corresponding proof change;
- make `check-proof-cost.sh` one of the gate stages (it is written and **not wired** — a heartbeat ceiling that nothing enforces);
- in Experiment B2 (E2 contribution), mount the tool directory **read-only** in the arm that must not repair it.

**Cost.** ~4 h. This is the one item on the list that should block a run rather than accompany it: an experiment that measures "agents improve tools" while allowing them to weaken gates measures the wrong thing.

---

## 9. Negative results — are failures recorded as rigorously as successes?

**Threat.** A dataset of accepted improvements is a publication bias generator.

**What holds.** This is the project's strongest habit. `docs/21` has `declined`, `deferred` and `filed` rows with reasons; two deployments in the ledger are explicitly marked "not recorded"; four failed tasks were rejected during apparatus validation and the rejection list is in the review document; the case study records a self-contradiction it found in its own numbers.

**What is missing.** A **failed-improvement log**: an improvement accepted, then reverted, with the reason. Three candidates exist in the git history (`serve-variant.sh` first fix, `kernel-index.sh` gen-2, the `0119c2e` selftest) but they are recorded as fixes-of-fixes, not as *improvements that failed*. Add the column, and state the denominator: 41 ledger rows, 38 accepted, 1 declined, 1 deferred, 1 filed, and of the 38, **3 reverted**.

**Cost.** ~2 h of git archaeology.

---

## What this changes about the plan

Three items should precede any run, because they are cheap and their absence invalidates the result retroactively: **per-run manifest (§2)**, **hash-pinned challenge file (§8)**, and **the third task family (§3)**.

Three can run alongside: cost accounting (§6), attribution join key (§7), failed-improvement log (§9).

One is an experiment in its own right and might be a better second paper than the environment comparison: **persistence of message-resident versus file-resident knowledge across compaction (§5)**, specified in `COMPACTION-EXPERIMENT.md` (four arms). It is cheap, it has a clean mechanism, and the observation that motivated it exists in the frozen corpus — as a single documented boundary crossing (15:17:01), not the three that the first draft claimed.
