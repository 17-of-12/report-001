# LITERATURE-REVIEW — what already exists, what that kills, and what is left

**Trigger.** A methodological review of 2026-11-28 supplied a preliminary survey and recommended that no expensive experiment be run until a formal review and a novelty matrix exist. This document is the first instalment: the 16 cited works verified, the four that change our position analysed, and the claim space reduced to what survives.

**Verification status.** Every work below was checked against the arXiv API by identifier (`export.arxiv.org/api/query?id_list=…`): title, authors, submission date and abstract read directly. **All 16 exist and all 16 abstracts support the characterisations in the review.** Status codes: **V** = abstract read and quoted here; **V⁻** = title/authors/date verified, abstract not yet read in full.

**What this document is not.** A 30–50 paper review. §7 states the protocol and the work still owed.

---

## 1. The four works that change our position

### 1.1 `2604.25850` — Agentic Harness Engineering (AHE), Lin et al., Apr 2026, rev. Nov 2026 — **V**

> "ten AHE iterations lift pass@1 on Terminal-Bench 2 from 69.7 % to 77.0 %, surpassing the human-designed harness Codex-CLI (71.9 %) … The frozen harness transfers without re-evolution: on SWE-bench-verified it tops aggregate success at 12 % fewer tokens than the seed, and on Terminal-Bench 2 it yields +5.1 to +10.1 pp cross-family gains across three alternate model families … Ablations localize the gain to tools, middleware, and long-term memory."

**This establishes our central hypothesis, with a better design than ours.** Fixed model, evolving environment, measured gain, measured transfer, and an ablation that localises the gain. Paper #3 as we designed it is a weaker replication of §1.1 on a smaller workload. That conclusion is not avoidable and should not be softened.

Its three "observability pillars" are also the design rules our own environment lacks:

| AHE pillar | what it forces | what our `docs/21` ledger does instead |
|---|---|---|
| component observability | every editable component has a file-level representation, so an edit is revertible | our changes are commits; revertible, but not represented as units of an action space |
| experience observability | trajectories distilled into a drill-down corpus | our friction dataset, smaller and hand-classified |
| **decision observability** | **every edit carries a self-declared prediction, verified against the next round's outcomes** | **nothing** — our 41 ledger rows record what changed and why, never what it was expected to do or whether it did it |

**Adopt decision observability immediately**, independently of whether we ever run paper #3. It is a column pair in `docs/21` (`predicted_effect`, `verified_effect`) and it converts our ledger from a diary into a falsifiable record. That is the single most valuable thing this review has produced.

### 1.2 `2610.34938` — How Do Coding-Agent Harnesses Self-Evolve? Treude & Baltes, Oct 2026 — **V**

> "125 proposals from `retro`, implemented 24, evaluated 12 harness changes on later issues … Among the seven evaluations in which sessions without the change encountered the targeted problem, two changes eliminated the targeted action, one reduced its occurrence, four showed no reduction, and some changes added work on unrelated issues."

**This is our E1 mechanism, evaluated properly, and the verdict is mixed.** They ran the with/without comparison we have not run. Our result — 0 → 45 % of dispatches reporting friction, 69 items, 16 traceable to a change — is a **compliance** result. Theirs is an **efficacy** result, and efficacy is roughly 3-in-7.

The consequence is a reordering of our own findings, not a defeat: *inducing reports is easy; turning reports into measured improvement is not.* Our corpus now has prior art for the first half and, in their 3-in-7, the number our 16 unattributed changes should be compared against.

One detail is worth citing precisely because it matches our taxonomy: they found "18 of 43 lint-related proposals recommended a practice regardless of what had happened" — a *practice* recommendation rather than an *event* recommendation. That is our event-anchored vs generic distinction, independently observed.

### 1.3 `2602.11988` — Evaluating AGENTS.md, Gloaguen et al. (ETH), Feb 2026 — **V**

> "providing context files does not generally improve task success rates, while increasing inference cost by over 20 % on average … while instructions in the context files are well followed by coding agents, repository overviews … are not helpful … context files are useful for specifying non-standard coding practices."

**This is a competing prediction against Experiment C's central hypothesis**, and it is the most dangerous paper in the set, because arm C → B *is* an `AGENTS.md` growth experiment (121 → 397 lines, 10 → 36 traps).

But its own conclusion gives us a narrower, better hypothesis. Our traps are almost entirely **non-standard practices**: an AMD toolchain not on `PATH`, a gate that does not check certificates, a fixture valid only for one program hash. Their finding predicts *no general gain*, *higher cost*, and *gain concentrated where the practice is non-standard*. Their evidence does not separate those three, because they do not vary content maturity.

**Revised Experiment C hypothesis, sharper and falsifiable:** a context file that specifies non-standard practices reduces steps-to-green **on tasks that require those practices** and increases token cost on tasks that do not. That is a two-cell prediction, it is consistent with both 2602.11988 and 2601.20404 (§2), and it is measurable with the apparatus we already have.

### 1.4 `2611.09802` — When Instruction Files Go Stale, Mehtiyev et al., Nov 2026 — **V**

> "we analyze 732 trajectories … Although agents generally recovered from the immediate failures, **none repaired the underlying instruction file**."

**This is the closest prior art to E2, and it is a base rate of zero in 732 trajectories.** Our single instance — an agent repairing a missing `__main__` guard in `challenge.py` — is therefore a counterexample to a documented regularity, not an anecdote in a vacuum. That is a much better position to be in, and it obliges us to say what differed:

- their agents hit a **stale** instruction and worked around it; ours hit a **broken tool** and fixed it;
- theirs had no mandate covering the instruction file; ours was executing an assignment whose explicit fifth step was "regenerate the patch and pass the gate", so tool correctness was inside the assignment;
- theirs repaired nothing across 2 models and 3 instruction kinds.

**Testable consequence:** repair happens when the defect lies inside the agent's declared scope, and not otherwise. That is one sentence, it is falsifiable, and it is a better contribution than "E2 exists".

### 1.5 `2610.31710` — Compact-Bench, Sun et al., Oct 2026 — **V**, and the prior art for our compaction observation

> "LLM summaries retain at most 16.0 % of recurring details, compared with 79.1 % for mechanical extraction; production summaries retain 15.7 % at the first boundary."

Our motivating observation — a toolchain path live 19 s before a boundary and absent 55 s after it — is an **instance of the 15.7 % first-boundary figure**. The phenomenon is documented; the rate is theirs, not ours.

Also relevant: Compact-Bench pairs full-history and summary-only continuations from a shared repository state, and scores recurring details. **That method is better than the six-fact battery in `COMPACTION-EXPERIMENT.md`** and should replace it: same intervention, an existing instrument, and a directly comparable number. What remains ours is the population (27 B local, 143 k window, formal-engineering workload) and the intervention (externally persisted, verified facts), not the phenomenon.

### 1.6 `2610.31778` — Benchmarks Are Surprisingly Compaction-Friendly, Salle et al., Oct 2026 — **V**

> "For the two 1M context models, the compaction threshold does not measurably affect the task performance … No compaction method outperforms default self-summarization … on ProgramBench, the first compaction summary already drops about one third of the task's anticheating rules."

This is the strongest reason the compaction work is still worth doing, and it also confines it. **Compaction is friendly to 1M-context frontier models and unfriendly to a 27 B local model at a 143 k trigger** — the regime where our observation lives. Any claim must be stated as conditional on that regime, because in the frontier regime the effect is not detectable.

### 1.7 The rest of the verified set

| id | title / authors / date | status | bearing on us |
|---|---|---|---|
| `2510.04618` | Agentic Context Engineering, Zhang et al., Oct 2025, rev. Mar 2026 | **V** | evolving-context accumulation with curation; overlaps our documentation corpus, stronger instrumented |
| `2505.22954` | Darwin Gödel Machine, Zhang et al., May 2025, rev. Mar 2026 | **V** | self-modification with evaluation; our E2 differs in *where* the discovery happens, as the review says, but that is a design distinction, not yet a result |
| `2610.34241` | Beyond Benchmarks: small open-weight models doing real work, Jain, Oct 2026 | **V** | closest to our local-first setting; documents delegation **not** reducing frontier cost per verified outcome — directly relevant to our own §4 claim about cost per completed task, and a caution against our economics framing |
| `2611.25673` | CompAct-Bench, Chen et al., Nov 2026 | **V** | a third compaction benchmark; strengthens the "reuse their instrument" instruction |
| `2606.14589` | Silent failures in a production LLM agent runtime, Wu, Jun 2026 | **V** | five-class silent-failure taxonomy; "≈70 % of silent failures were caught by human user-view observation, not tests or audits" — an argument for E3 that is stronger than ours, and evidence that monitors under-detect |
| `2601.20404` | On the Impact of AGENTS.md Files, Lulla et al., Jan 2026 | **V** | **contradicts 2602.11988 on efficiency**: −28.64 % median runtime, −16.58 % output tokens, comparable completion. The conflict is unresolved and is itself a gap our design can address |
| `2611.02028` | LARK, Zhang et al., Nov 2026 | **V** | the project's own basis; establishes LLM-generated GPU kernel verification, so "agents can prove GPU kernels" is not novel |
| `2610.24548` | Proving LLM-Generated GPU Kernels Correct and Safe, Browne et al., Oct 2026 | **V** | Lean + VerCors, floating-point semantics, thread safety, race freedom — the closest formal-verification prior art, and it is CUDA/Velvet rather than AMD/Loom |
| Microsoft CompactionBench (Oct 2026); "Learning What Not to Forget" (EMNLP 2026 industry); IEEE TSE trajectory-analysis survey | — | **unverified** | cited by the review; no identifier resolved here. Treat as leads, not citations |

---

## 2. Novelty matrix — what we may still claim

| our candidate contribution | prior art | verdict |
|---|---|---|
| Improving capability without changing weights | **AHE 2604.25850** — measured, transferred, ablated | **abandon as a claim.** Cite, do not duplicate |
| Autonomous harness modification | AHE; Darwin Gödel Machine; 2610.34938 | **abandon standalone** |
| Friction reporting improves the environment | 2610.34938 (3-in-7 efficacious) | **narrow to compliance-vs-efficacy**: we measure what they did not — a local model, a formal workload, and the compliance rate with its decay in long sessions (0 % in the 9 h session) |
| Cross-model transfer of environmental gains | AHE (+5.1–10.1 pp, three families) | **abandon.** They own it |
| Persistent operational memory | ACE; Compact-Bench; "Learning What Not to Forget" | **narrow** to the regime: 27 B local, 143 k, proof-checked work, verified facts with expiry |
| Local models doing extended engineering | 2610.34241 (−and its delegation cost caution) | **keep, as a case study, not an efficacy claim** |
| Explicit vs emergent repair | 2611.09802 (**0 repairs in 732 trajectories**) | **keep — strongest remaining cell.** One documented counterexample plus a falsifiable scoping hypothesis |
| Comparing detection mechanisms (E1–E4) | partial: 2606.14589 (human vs monitors), AHE (outcome-based), 2610.34938 (self-review) | **keep, with one genuine gap: no prior work uses a *proof checker* as the improvement signal** |
| Long-horizon local engineering with formal correctness | LARK, 2610.24548 cover frontier/CUDA | **keep, narrow** — AMD, local, and the refutation of a deployed bound |
| AMD-specific verified kernel infrastructure | 2610.24548 is CUDA/Velvet; no AMD/Loom equivalent found | **keep** — but this is WaveTheorem's claim, not this programme's |

### The one contribution that appears to have no prior art

**E4 as a mechanism: an independent proof checker as the environmental-improvement signal.**

Every mechanism in the surveyed literature is driven by task outcomes (AHE), agent self-review (2610.34938), retention metrics (Compact-Bench), human observation (2606.14589), or test suites. None is driven by *proved negatives* — a deterministic oracle that can say "the code's own assumption is false", which is what `chunk1_assume_bound_refuted` did to a deployed `index.assume` bound (`2097216` false for C = 256; true bound `2097407`; a 191-wide violating band).

That is a different kind of signal: it cannot be produced by the agent, it does not depend on the agent noticing anything, and it disputes the specification rather than the implementation. It is also the only mechanism in our set with a **cost signature that does not scale with agent turns** — a proof attempt is bounded by the checker's runtime.

**Proposed first paper, revised:** *Proof-checked environmental improvement: what a formal verifier finds that agent reports, monitors and humans do not.* Data: 242 theorems; one refutation of a shipped bound; E1 at 0 → 45 % with 0 % in the long session; E2 at 1 instance against a 0/732 base rate; the 9 h 15 min local session as the setting. Claim: the E4 signal is qualitatively different from the other three and is the one that can find a false specification. Everything about capability amplification becomes *cited prior art*, not our claim.

---

## 3. What changed in our own documents

| document | change |
|---|---|
| `PROSPECTUS.md` | §1 no longer implies the general question is open; cites AHE 2604.25850 and 2610.34938 in the first paragraph; §7 questions replaced with ones that assume the prior art |
| `PROGRAM.md` | #3 (environmental amplification) demoted from "high value" to "**replication risk — only run where AHE's population differs**"; #4 promoted |
| `EXPERIMENTAL-DESIGN.md` | C's hypothesis split into the two-cell prediction of §1.3; B's claim reworded as compliance-vs-efficacy with 2610.34938 as the reference number |
| `COMPACTION-EXPERIMENT.md` | fact battery to be replaced by Compact-Bench's instrument and scoring (§1.5); claim confined to the 143 k local regime (§1.6) |
| `docs/21` (live project) | `predicted_effect` / `verified_effect` columns — AHE's decision observability, adopted without waiting for any experiment |

---

## 4. Honest assessment

The general principle of this programme is **published, measured, ablated and transferred** by someone else, on a stronger benchmark, with a design that answers the question our first experiment was built to ask. Continuing to design Experiment C as originally specified would waste ~40 h of inference to produce a weaker version of a 2026 result.

What survives is smaller, and it is not nothing: the proof-checker signal, one counterexample to a zero base rate, a local-regime compaction question, and a case study with unusually complete provenance. That is a paper if the claims stay inside it, and a retraction if they do not.

---

## 5. The work still owed before freezing any design

The review asked for 30–50 papers with ten recorded fields each. That is ~2–3 days of dispatch, and it should run before the pilot, not after. Protocol:

**Fields per paper:** hypothesis · method · models and hardware · n and benchmarks · findings (with the number) · limitations · overlap with us · unanswered question · code/data availability · replication or extension opportunity.

**Queries to run** (SearXNG + arXiv full-text + Google Scholar via the review's own leads): `agent harness evolution`, `self-improving agent harness`, `context compaction long-horizon agent`, `operational memory agent verification`, `AGENTS.md effectiveness`, `silent failure agent runtime`, `verified GPU kernel LLM`, `experience-driven agent improvement`, `test-time adaptation coding agent`, `formal verification agent environment`.

**Inclusion:** 2024-01 onwards; any work measuring a change to an agent's *environment* with a fixed model, or any compaction/memory study on coding agents. **Exclusion:** prompt-engineering-only papers with no environment change.

**Output:** `LITERATURE-REVIEW-2.md` with ≥30 entries in the ten-field form, plus an updated §2 matrix where each verdict is either "prior art exists, cite" or "no prior art found, with the queries used".

**Dispatch note.** Subagents have web access; a 30-paper sweep is 3–4 parallel investigators with a fixed output schema, then a verification pass by hand on every claim that changes a verdict. Nothing enters the matrix from an abstract alone.
