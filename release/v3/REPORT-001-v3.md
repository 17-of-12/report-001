# Beyond Model Scale: Local-First Autonomous Engineering Through Friction-Driven Environmental Improvement and Formal Verification

**17 of 12 Research — Technical Report 001, revision 3**

**Shawn Austin** — 17 of 12 Research — austinsr@17of12.com — 28 November 2026

---

## Abstract

Local-first AI adoption is usually argued on cost. This report argues it on a second axis: where engineering judgement is spent. We describe a working division of labour in which an expensive, remotely hosted model formulates an engineering assignment and an inexpensive, locally hosted 27-billion-parameter model executes it, and we report one completed instance of that division in a setting where the output can be checked independently of the agent's own assessment.

The executed assignment ran for 9 h 15 min 08 s across 1,577 assistant turns and 31 automatic context compactions, received one human message and no steering messages, made no remote inference calls, and cost nothing in metered fees. It produced 54 machine-checked Lean 4 theorems (1,975 lines, zero `sorry`), a certificate verified in 18.272 s, and a patch that re-proves from a pristine upstream base. The surrounding six-day project produced 242 theorems and eight verified deployments, at $3.95 in metered remote charges for the whole study.

Three research questions organise the report. **RQ1, local execution capability**: can a fixed-weight local model sustain a complex formal assignment through thousands of interactions and repeated compactions? One instance says yes, under conditions we state precisely. **RQ2, environmental accumulation**: how do agents identify deficiencies in their operating environment, and how are those discoveries converted into persistent improvement? We report an instruction that moved friction reporting from 0 of 43 dispatches to 33 of 73, and then produced no report at all in the nine-hour session, while that session repaired a broken verification tool in passing. **RQ3, intelligence allocation**: how should local and external models be combined? We give an architectural framework motivated by the work, and we do not claim an optimal allocation: no comparison was run.

The environmental material supports a further hypothesis, which we state and then test against the project's own transcripts: that environmental maturity lets an agent anchor a task earlier, and that earlier anchoring improves what survives later compactions. The measured record does not support the strong form of that hypothesis — first-implementation latency does not fall with project maturity, and the one robust correlation (rho = +0.55) runs opposite to it — while the one positive case suggests the mechanism is a property of what the handoff contains rather than of when work begins (§5.7).

We do not claim that this workflow beats any alternative, and the general principle that an environment can improve while a model does not is published with stronger evidence than ours. What this report adds is a fully documented instance, the exact scope in which its proofs hold, several failure modes that the literature's positive results do not show, and one hypothesis the evidence declines to support.

## 1. Introduction

### 1.1 Why local-first, beyond the bill

The usual argument for running models locally is price per token. That argument is real but incomplete, and in engineering work it is not the interesting one.

An engineering assignment has two kinds of cost. There is the cost of deciding what to do, which is paid once and benefits from the strongest available reasoning. And there is the cost of doing it, which is paid thousands of times, in failed builds, re-read files, retried commands and compactions, and which benefits from being free at the margin. A single nine-hour session in this project made 1,591 tool calls and 31 compactions; fifty of those iterations were failures, each of which had to be observed, diagnosed and retried.

A model that costs a fraction of a cent per thousand tokens makes the second kind of cost vanish. A model that costs dollars per thousand tokens makes an engineer hesitate before the twenty-fourth failed build, and hesitation in an iterative loop is expensive in a way that never appears on an invoice.

That is the thesis. This report is an account of one instance of it, with the numbers, the failures, and the limits.

### 1.2 Three research questions

**RQ1 — Local execution capability.** Can a fixed-weight, locally hosted language model sustain a complex formal engineering assignment through thousands of interactions and repeated context compactions?

**RQ2 — Environmental capability accumulation.** How can autonomous agents identify deficiencies in their operating environment, and how can those discoveries be converted into persistent improvements that later work inherits? A stronger form of the question, which this report also addresses and does not confirm, is whether accumulated improvement compounds: whether agents in a mature environment engage with the substance of an assignment earlier, and whether that earlier engagement survives context compaction (§5.7).

**RQ3 — Intelligence allocation.** How can locally hosted and externally hosted models be combined so that computational resources are allocated according to what a task actually requires?

RQ1 has a documented instance, which §4 reports. RQ2 has observational evidence and several instructive failures, which §5 reports. RQ3 has a framework derived from this project's practice and no controlled comparison, which §6 states as such.

### 1.3 What this report is

A technical research report: one project, documented from its own records, with the evidence packaged. It is not a controlled experiment, and the difference governs every causal sentence. Where a mechanism is described, it is a mechanism we built. Where an effect is claimed, it is measured within this project. Where a comparison with an alternative would be needed to support a general claim, the report says the comparison was not run.

### 1.4 What this report is not

It is not a benchmark. It is not a claim that small models are sufficient for engineering in general, nor that local inference is cheaper than a metered API for a team without local hardware. It is not a demonstration that the environment caused the outcome, because no arm without the environment was run. It does not assert novelty for the idea that improving an agent's environment raises its effective capability; that result is published, and §9 cites it with the numbers that beat ours.

## 2. Background

### 2.1 The verification problem

GPU kernels are written in a low-level, hardware-specific style and are usually validated by testing on representative inputs. Testing gives evidence, not a guarantee, and the gap is widest exactly where kernels are optimised: an index transformation that holds for one tile geometry and fails for another passes every test whose shapes are forgiving.

The project's own strongest result is of this kind. A deployed kernel's `index.assume` bound was `2097216`. For the shipped tile configuration the correct bound is `2097407`, and the violation is a 191-wide band rather than a point: `chunk1_assume_bound_refuted` proves the deployed value false, and `chunk1_bound_violated` exhibits the violating range.

Two qualifications belong with that result. First, it is a statement about arithmetic: the assumed quantity is not an upper bound for the launch configuration. Whether the false bound produces an out-of-bounds access on the device is a separate empirical question that this project did not demonstrate. Second, the kernel was correct with respect to its stated assumption, and the pipeline saw nothing inconsistent: every dispatch succeeded, every test passed, every artifact hash matched the ledger.

### 2.2 The certificate

A kernel enters the verifier with a bundle: kernel text, a manifest of obligations, and the facts it is allowed to assume. The certificate discharges four obligation families over a pinned kernel set: address bounds, race freedom, exactly-once coverage, and outside-preservation.

Each obligation is a Lean theorem. The project audits axiom footprints at build time against an allowlist of three foundational axioms, `propext`, `Classical.choice` and `Quot.sound`, and fails the build on anything else. What that rule actually forbids is worth stating precisely, because the mechanism is commonly misunderstood: measured on the pinned toolchain, `omega` proofs depend on `propext` and `Quot.sound`; `bv_decide` depends on all three and introduces no native axiom; `decide` introduces none; and `native_decide` introduces a per-theorem axiom named after the theorem, which the audit rejects. The audit does not judge whether a tactic looks trustworthy, it inspects the dependencies the kernel recorded.

The allowlist is therefore a ceiling, not a description of what a given theorem uses. Footprints in this project are typically smaller: the value theorem produced in the session of §4 depends on `propext` and `Quot.sound`, without `Classical.choice`, and audited campaign declarations such as `chunk1_max_swa` depend on none.

Of the audited declarations, 217 have their footprints checked and 25 helper lemmas (congruence, `simp` support, alignment monotonicity, device constants) do not; the gap is recorded in the project's documentation rather than closed.

A second checker, `nanoda`, re-verifies an exported proof term independently. Its own permitted set is slightly wider, adding `Lean.trustCompiler`. It runs with a mandatory sabotage control: a deliberately corrupted certificate must be refused, or the run is invalid.

### 2.3 The empirical ladder

Proving a kernel computes the right function does not prove it is faster, and exact-arithmetic equivalence does not prove floating-point equivalence on the device. Equivalence is therefore separated into three levels — L1 on captured inputs, L2 across a workload, L3 across a long soak — each with its own acceptance rule. The card is the only authority on speed. Wall-clock measurements drift by up to 5 % across days and repeat to about 2.5 % within a session, so a 1–3 % improvement requires at least sixteen adjacent paired runs.

## 3. The platform and the division of labour

FIGURE:figs/fig1-architecture.pdf|The executed path and its feedback loops. Solid arrows are the execution path for the session of §4; dashed arrows are the feedback loops that produced environmental change over the six-day project.

### 3.1 What 17 of 12 provides, and what this report used

WaveTheorem is an application of a larger autonomous engineering platform. The distinction matters for reading the results: the environment described here was assembled for this project, and not every platform capability was involved in the reported session.

| platform component | purpose | used in the session of §4 |
|---|---|---|
| orchestration and dispatch | assignment formulation, delegation, host-aware queuing | yes, for tasking |
| local inference fleet | sustained engineering execution at zero marginal API cost | yes |
| context management and compaction | sessions beyond the native context window | yes, 31 times |
| observational memory | operational knowledge carried across sessions | yes, as a compaction input |
| friction reporting and ledger | identification and adjudication of environmental limits | instruction present, no report produced |
| verification tooling | independent assessment of engineering artifacts | yes |
| retrieval and reranking over historical experience | selection of relevant prior work for a new assignment | not used |
| job-type classification | routing assignments by kind across projects | not used |

The last two rows are capabilities of the platform, not components of the reported result, and no claim here depends on them.

### 3.2 The division of labour

Assignment construction was done by an orchestrator: in practice a remotely hosted frontier model directed by a human operator. Execution was local. We call this externally tasked, locally executed autonomous engineering, and the provenance of each component is worth tabulating, because labour and judgement have different sources.

| component | source |
|---|---|
| research objectives | human |
| assignment construction | human-directed, remotely hosted orchestrator |
| engineering execution | local 27 B model |
| context management | local compaction model |
| in-execution engineering decisions | local agent |
| tool execution | local infrastructure |
| proof checking | Lean, offline |
| human intervention during execution | none |
| remote model calls during execution | none |

A human engineering organisation works this way when a principal scopes an assignment and staff execute it. The evidence supports execution autonomy, and this report uses the word in that sense only.

Assignment prompts followed a fixed structure: facts given, so the agent does not spend turns rediscovering a path or a hash; command chains to copy; numbered steps with the check for each; acceptance criteria stated as commands whose output must be pasted; boundaries naming which hosts and files are in scope; and a required report format. The handoff is cheaper than the rediscovery it prevents.

### 3.3 The floor file

`AGENTS.md` is the project instruction file, read every session: tree layout, pinned artifact identities, command chains, the facts an agent would otherwise grep for, the numbered traps that have already cost someone a day, and the rules of engagement. It began at 8,853 bytes with 10 numbered items and ended the six-day window at 33,146 bytes with 36.

The literature on such files is genuinely divided, and §9.3 states both sides.

### 3.4 Gates, and the difference between a gate and a report

The CPU-only verification gate builds the proofs, runs the axiom audit, performs the independent `nanoda` check with its sabotage control, re-checks one specific certificate (slot-copy-reduced) when the pinned checkout is present, compares the live deployment hash against the ledger, and verifies patch completeness.

A gate stops work; a report becomes a line in a document. Most durable improvements in this project are former reports promoted to gates.

One scope note matters for §4: the zero-state value certificate produced in the session is not among the certificates the gate re-checks. Its verification is a separate invocation, and the gate's exit status and the certificate's status are two distinct results, reported separately throughout.

### 3.5 The fleet

Execution ran on local servers: a 27 B model on two R9700s with several batched slots, a 62 GB single-file model on a unified-memory APU, a 35 B mixture-of-experts on a second APU, and a small model used only for compaction. Dispatch was host-aware, with queuing rather than contention.

Of the 5,533 assistant turns in the engineering record, 4,057 (73.3 %) ran on local models and 1,476 (26.7 %) on remote ones. All compaction and observational-memory work ran locally at zero marginal cost.

Counting rule, stated because the numbers are easy to conflate: the frozen archive holds 6,110 assistant turns across three top-level sessions and 73 dispatched sessions. Of those, 577 belong to the research and evidence-collection work that produced this report, and 5,533 to engineering. Only the engineering turns are cited as engineering results.

## 4. RQ1 — Local execution capability

### 4.1 The assignment

The session began at 2026-11-28T11:51:42.435Z with a single human message containing a five-step assignment: complete the value half of a zero-state certificate by defining the extraction function and proving it equal to the specification for the pinned demonstration shape; render the theorem into the certificate generator; update the claim manifest so that only what is proved is claimed, marking outside-preservation as not attempted; regenerate the release patch and re-prove it from a pristine base; run the full gate. The report was to end with a friction section.

### 4.2 Results

| stage | outcome | evidence |
|---|---|---|
| value module | 1,975 lines, 54 theorems, zero `sorry`, 10 staged commits | clean build, axiom audit |
| nine-lemma ladder to `extract = spec` | proved for the pinned shape | `#print axioms` |
| rendering theorem `value_matches_spec` | landed in the generator | commit `079e1c0` |
| obligation bound to the theorem | claim now discharged | commit `034d07a` |
| certificate regenerated, claim flipped | patch re-proved | commit `03683fe` |
| lint correction | clean tree | commit `1e12ac5` |
| certificate and gate | `lark verify` VERIFIED in 18.272 s; comparator 5/5; regression gate exit 0 | commit `0f008a8` |

The design note required the value half to add O(1) kernel work rather than evaluate the state directly, and the agent took that route: an integration adding 54 theorems moved certificate verification time from 18.6 s to 18.272 s, within noise of the prior structural certificate.

### 4.3 Measurements, from the transcript

| metric | value |
|---|---|
| start to end | 11:51:42.435Z to 21:06:50.910Z |
| runtime | 33,308.475 s = **9 h 15 min 08 s** |
| assistant turns | 1,577 |
| messages | 3,170 |
| input / output / cached-read tokens | 7,445,162 / 2,242,005 / 145,668,416 |
| aggregate processed tokens | 155,355,583 |
| reasoning tokens | 1,773,868 (79.1 % of output) |
| peak context | 144,686 tokens |
| context compactions | 31 |
| tool calls | 1,591 (1,383 shell, 142 read, 51 edit, 9 write, 5 ls, 1 recall) |
| human messages | 1 (the assignment); zero steering messages |
| subagent invocations | 0 |
| remote inference calls | 0 |
| model switches after initialisation | 0 |
| metered inference cost | **$0** |

The model was Qwen 3.8 27B, IQ8R (`w8a8_fwht128`), weights 30,876,340,224 B with SHA-256 recorded, served by `radiance` 2.2.0 at a pinned container digest, tensor-parallel over two R9700s, six sequence slots, 200 k context, int8 KV cache. The endpoint alias historically read Qwen 3.6; the weight hash is the authority and is recorded in the archive.

### 4.4 Scope of what was proved

The certificate establishes, for a pinned kernel set, bounds, race freedom, exactly-once coverage, and outside-preservation. The value theorem establishes that the specified extraction function equals the specification for one pinned demonstration shape. Outside-preservation for that path is not attempted and is declared so in the manifest. Nothing in the certificate is a statement about compiled machine code, and deployment rules require L2/L3 evidence before any card change is attributed to a proof. Two live properties of the deployed binaries — ring-buffer modulo structure and endianness — have no theorem at all and are covered only by measurement.

### 4.5 Where it struggled

Nine builds failed before the ladder's fourth lemma landed. A `simp` made no progress and was replaced by an explicit rewrite. A coercion defaulted to `Nat` where `Int` was needed. A line break before a `.foldl` changed the parse. One environment fact, that the toolchain is not on `PATH`, was established, used, then re-established after a compaction boundary (§7.2).

Of the 1,591 tool results, 351 (22.1 %) contain a Lean or shell failure diagnostic under a stated pattern: line-initial `error:`, "command not found", "made no progress", "unknown identifier or constant", "type mismatch", "failed to synthesize", "unsolved goals", "No such file". The harness's `isError` flag marks only 36, which is why failures are counted from diagnostics rather than flags. Roughly one failure in five is normal for this work, and it is part of the RQ1 answer: what a local model needs is not the absence of failure but failures that are cheap to detect and cheap to correct.

## 5. RQ2 — Environmental capability accumulation

### 5.1 The protocol

Seventeen hours into the project, the floor file gained a section requiring every agent to end its report with a friction section: unclear or contradictory directions, tool defaults that surprised it, tooling it needed and did not have. The orchestrator adjudicated each item, recorded the decision in a ledger, and folded accepted items into the environment before the next dispatch.

### 5.2 An uncontrolled before-and-after comparison

The instruction landed mid-project, which permits a before-and-after comparison over the project's dispatched sessions. It is not a designed experiment: the instruction was never withheld from a comparison set, no arm was randomised, and the dispatches differ in task, model and length.

| window | dispatched sessions | with a friction section |
|---|---|---|
| before the instruction | 43 | 0 (0 %) |
| after | 73 | 33 (45 %) |

Counting rule: 116 dispatched sessions belong to this project, from an event set of 118. One belongs to a different project, and one is a research dispatch from the evidence-collection work that produced this report; both are excluded, and excluding them changes the after-window from 34 of 75 to 33 of 73. The instruction's timestamp is 2026-11-25T20:10:17Z, the commit instant; the commit's local clock read 15:10:17 UTC-05:00, and an earlier revision of the dataset recorded the UTC instant with the local offset appended, which, read literally, would move the boundary five hours later and misclassify nine dispatches. The dataset now records the timestamp in UTC with the local reading noted separately.

Sixty-nine items were collected. Agents classified 35 themselves (16 missing tooling, 8 misleading default, 6 unclear direction, 5 prompt defect); 34 arrived as narrative prose. Sixteen are traceable to a specific change on disk: a counter-extraction tool, three generations of a kernel line index, a fixture-provenance gate that refuses an out-of-bounds case before the card is touched, deploy-script refusal paths, and a measurement-methodology repair that invalidated a class of earlier benchmark numbers.

The transition from zero to routine is a behavioural observation about instruction-following. It says nothing about whether the resulting changes helped, and §5.6 explains why this project cannot answer that.

### 5.3 The same protocol failed in the long session

The nine-hour session's assignment required a friction section. It produced none.

This is not refusal. Two explanations are consistent with the transcript and neither is established. The first is structural: the mechanism assumes a reporting boundary per dispatch, and a nine-hour single-assignment session has one boundary, at the end, after 31 compactions. The second is priority: at the close of a long task, finishing the deliverable may outrank a housekeeping section. Separating them requires an intervention this project did not run.

The absence was verified mechanically. Searching the transcript for the section header returns hits only in the system prompt, the assignment text, and compaction records carrying the instruction's own wording. No assistant message contains a friction report.

The practical implication is the interesting part: a reporting requirement placed at the end of a long assignment may be a poor design, and reporting at milestones — each verification failure, each restore — is a plausible alternative that remains untested.

### 5.4 The repair that happened instead

In the final hour the session noticed, while reading its own tooling, that `python/wavetheorem/challenge.py` had no `__main__` guard. The invocation documented in the package README therefore imported the module and exited 0 having done nothing: a silent no-op that had been believed for weeks. The agent fixed it and mentioned it in passing; later agents inherit the repair.

One instance, one session, no reporting slot and no adjudication.

### 5.5 Four mechanisms, and what each can see

| mechanism | origin of improvement | evidence in this project |
|---|---|---|
| explicit feedback | agent reports friction, orchestrator adjudicates | 33 of 73 dispatches after the instruction; 0 of 43 before |
| emergent remediation | agent discovers and repairs an obstacle mid-task | one instance: the `__main__` guard |
| instrumented detection | a deterministic check flags an anomaly | mechanisms exist (ledger hash check, fixture stamps); no recorded case of catching something a human had not already noticed |
| formal verification | a proof exposes a false assumption | one instance: the shipped `index.assume` bound |

The fourth row is the one this project can speak to with a machine-checked artifact, and §9.6 states how far that extends. The mechanisms are not disjoint: an agent reading its tooling can find what a monitor would find, and did, once.

A related study of stale instruction files analysed 732 trajectories and found that agents generally recovered from immediate failures but repaired the underlying instruction file in none of them. Our single repair invites comparison, and the comparison should be careful: their agents were routing around a stale instruction, where leaving the file alone is correct, while our agent hit a broken tool on which its own acceptance check depended. The two observations are consistent with a common account, that agents repair what lies inside their declared scope and route around what does not. That account is a hypothesis here, not a finding.

### 5.6 What the ledger cannot tell us

Forty-one ledger rows record what changed and why. None records what the change was expected to do, and none records whether it did. This project therefore cannot say that any of its sixteen attributable improvements improved anything: only that they were made, that they addressed a reported obstacle, and that the environment they produced is the one the nine-hour session ran in.

That is a defect in our own instrumentation, and it belongs in a report about environmental improvement. A companion study that did run the with-and-without evaluation found 3 of 7 changes efficacious, 1 partially, 4 with no effect, and some that added work. Our sixteen unattributed rows should be read against that figure rather than against optimism.

### 5.7 Early task anchoring: a hypothesis and what the transcripts say

**The hypothesis.** Improvements to an agent's environment may act through a mechanism beyond the removal of specific obstacles. If an agent reaches substantive task material sooner, a larger share of the session history that the compactor later reads concerns the task itself, and the compacted state may then carry objectives, constraints and reasoning strategies with higher fidelity. On that account the benefit of a mature environment is not the ten or twenty turns of discovery it saves but the shape of the trajectory it makes possible.

Environmental improvements may therefore influence autonomous effectiveness through a mechanism extending well past direct elimination of operational friction. Under this hypothesis, documentation, task specifications, tooling and sane defaults do more than reduce token expenditure: they improve long-horizon continuity, reduce repeated discovery, and raise the probability that a long autonomous session ends with a verified artifact.

This is attractive and it is close to what the operator observed during the campaign. It is also untestable as stated, and where it is testable in this corpus it fails. What follows is the measurement.

**The observed impression.** During the campaign, the operator's impression was that agents in the mature environment began substantive proof work around the fourth assistant turn, against 15–30 turns early in the project. If true, that is a 73–87 % reduction in time to engagement.

**The measurement.** Using mechanical definitions — call-level classification of discovery, task-read, edit and verification actions, with definitions in the companion `METRICS.md` — across 70 engineering sessions:

| question | measurement | verdict |
|---|---|---|
| does time to first task-specific read fall with maturity? | 21 calls in the project's first session; 1–2 in every dispatched session after 25 November | yes, but the cause is documentary: handoff prompts began naming the design document in their first instruction |
| is the opening spent fighting the environment? | startup friction ratio 0.0 in the median session, never above 0.2, across all 70 sessions | no. the opening was spent reading, not failing |
| does time to first implementation fall with maturity? | medians by day 34, 38, 10, 25, 44.5 calls; range 6–99, median 25; the nine-hour session had 56 | no |
| does early implementation predict endurance? | Spearman rho between first-edit latency and session length = **+0.55** (n = 73); startup discovery vs session length = **+0.49** | it predicts it in the wrong direction |

The positive correlations have an economical reading: both first-edit latency and session length are proxies for task scale. A larger assignment takes longer to set up and produces a longer session. Assignment prompt length, the one scale measure available for every session, does not explain them (rho +0.10 and +0.11), which is a weak test — prompt length is a poor measure of what a task demands.

**What the evidence does support.** The nine-hour session's first compaction fired seven minutes in and produced a 4,629-character summary. Hand-checked against that summary: the objective, the design reference and the instruction not to rediscover it, the prohibition on substituting a route known to time out, the rule against weakening a statement to make it pass, and the axiom constraint were all present. The mechanism is visible in the summary text, which carries the assignment message verbatim under a user heading.

That is evidence for anchoring, and against the hypothesis in the form stated. The constraints survived because the **handoff stated them**, not because the agent reached the task early. The agent was immersed in the assignment from its first call — the prompt told it which document to read first — and the compactor preserved what the prompt had made prominent.

**What follows.** The proposition worth testing is narrower and better specified: an environment helps long-horizon retention by making constraints *prominent in the handoff*, not by shortening the path to work. That is testable in an afternoon with two handoffs differing in one sentence, and it is the version future work should carry.

**Metrics for that work.** Five quantities are defined precisely enough to be computed from a session corpus and are shipped with this report in `METRICS.md` and `task-engagement.json`: time to task engagement, time to first implementation, time to first verification, startup friction ratio, and compaction retention. The seventh quantity in the earlier formulation — "task context density" — is not measured here and should not be quoted until someone defines it.

## 6. RQ3 — Intelligence allocation

### 6.1 What was actually allocated

In this project the expensive model did the thinking that benefits from breadth: reading the state of the work, choosing the next obligation, composing a handoff with the facts and command chains an executor needs. The cheap model did the thinking that benefits from persistence: staying with one proof obligation for hours, retrying builds, correcting its own syntax errors.

That is an allocation policy, and its shape is not subtle. Task formulation is a single decision against a large context. Execution is thousands of small decisions against a narrow one. The two have different marginal costs and different failure modes, and it happens that the same division already exists in human engineering organisations.

| work | property | configured |
|---|---|---|
| research objectives, acceptance, adjudication | decided once, high consequence | human |
| assignment construction, decomposition, handoff | decided per task, wide context | remotely hosted frontier model |
| proof construction, build repair, patch regeneration | thousands of iterations, narrow context | local 27 B model |
| context management | continuous, cheap, high frequency | local small models |
| verification | deterministic | Lean, offline |

### 6.2 What is not established

No allocation was compared against another. We did not run the same assignment with a frontier model in the executor role, nor with the local model in the tasking role. A report on small open-weight models doing real coding work found that delegation to a local worker did not consistently reduce frontier-model cost when measured per verified outcome, and that is the right denominator; our record does not have it (§8.2).

What can be said is narrower and still useful: in this project the division held for nine hours without intervention, the local side never requested escalation, and the metered cost of the execution phase was zero. Whether another division would have been cheaper per verified artifact is unknown.

### 6.3 A decision rule to test, not a result

The framework this project suggests, offered as a hypothesis for future work: allocate to the local tier any work whose value is denominated in iterations, and to the external tier any work whose value is denominated in judgement. Iterations are cheap locally and expensive remotely; judgement is the reverse, because a wrong decision made once propagates through thousands of iterations.

The rule predicts where this project's failures were: the one strategic misjudgement came from the orchestrator, and the many tactical failures came from the executor, where they were also fixed.

## 7. Context management across 31 compactions

FIGURE:figs/fig2-timeline.pdf|Tool activity in ten-minute buckets across the nine-hour session. Grey lines mark compaction boundaries, green labels mark commits by stage, and the lower row shows the distribution of the 31 compactions.

### 7.1 The compactor

Compaction is structural and local: an observer model records observations as the session grows, a reflector consolidates them, a dropper evicts under pool pressure, and the compaction itself is algorithmic rather than a summarisation call. At the declared window and reserve, compaction fires near 143.6 k tokens; the session peaked at 144,686. Thirty-one boundaries over nine hours, at zero marginal inference cost, because all three workers are local.

### 7.2 One boundary crossing, documented

The whole of our evidence for knowledge loss is one event, not a rate.

The absolute toolchain path was established at 15:06:31Z, three seconds after a bare `lake` invocation failed, and was in use at 15:06:38Z and 15:06:42Z. Compaction 13 fired at 15:17:01.915Z. The bare invocation returned at 15:17:56Z and again at 15:18:00Z; the path was re-derived at 15:18:09Z by a `which lake` probe.

One boundary, two failed calls four seconds apart, 68 seconds of recovery. The recovery was cheap because a cheap probe existed, which is a property of the environment as much as of the compactor.

### 7.3 The retention asymmetry

Across 29 successful resumptions, strategic knowledge survived: objective, plan, position in the design table, progress through the proof, permitted axiom set. Tactical knowledge was re-derived: the toolchain path once, the renderer source location repeatedly (`docs/35` appears 104 times in the session's tool calls), constants already checked.

Documented traps were not re-derived; they were re-read. `AGENTS.md` was referenced 202 times and the ledger `docs/21` 66 times. That is correct behaviour for a file-resident fact, and it also means trap retention cannot be measured here: a fact that is re-read cannot be observed to be lost.

### 7.4 How this compares

Compaction retention has been measured elsewhere: LLM-generated summaries retain at most 16.0 % of recurring details against 79.1 % for mechanical extraction, and first-boundary production summaries retain 15.7 %. Our boundary crossing is an instance of that figure, not a new measurement.

Two further results bound what it can mean. A study of five compaction strategies across three frontier models found that for 1 M-context models the threshold did not measurably affect performance, and that no method beat default self-summarisation. Our regime is the opposite corner: a 27 B model, a 143 k trigger, 31 boundaries in nine hours, and a workload where a re-derived constant costs a build cycle. Any claim is conditional on that regime.

## 8. Operational economics

### 8.1 The direct numbers

The nine-hour session cost **$0** in metered inference. The six-day study cost **$3.9504**, reported as $3.95: a flash-tier model at $0.30 per million input, $1.20 per million output and $0.006 per million cached-read tokens gives $0.3555 + $0.8844 + $0.9945 = $2.2344 for 738 turns; a pro-tier model at $1.32, $3.96 and $0.044 gives $0.4237 + $0.6059 + $0.6864 = $1.7160 for 165 turns. The components round independently to $2.24 and $1.72, whose sum is $3.96; the discrepancy is rounding in presentation. Electricity for local inference over the study is approximately 13.6 kWh, about $1.63.

### 8.2 What those numbers exclude

Hardware. Two R9700-class accelerators and two unified-memory APUs are capital, and at any realistic amortisation the hourly cost of the local fleet exceeds zero by a wide margin. Operator time is not priced: 91 human turns in the main engineering session, 159 across all sessions if dispatched task prompts are counted. The compaction workers are local, so they are $0 in the same sense as the main session: no marginal charge, full capital cost.

The right denominator is cost per verified artifact, and our record does not have it. What can be stated is the metered cost of one successful nine-hour session and the completion behaviour of autonomous assignments; what cannot is a cost per verified outcome across a comparable task distribution.

### 8.3 What the economics do support

First, the marginal API cost of iteration is zero, and iteration is what this work consists of. Iteration still consumes electricity, hardware time and capacity that other work on a shared host cannot use. Second, a fixed-weight model plus a mature environment is a capital-good arrangement rather than a per-token one: environment and weights are reusable, and the recurring cost is power and depreciation. Both are properties of this deployment; a team with a generous API budget and no local hardware is not obviously worse off, and this report does not argue that it is.

## 9. Related work

### 9.1 Environmental improvement is established

Agentic Harness Engineering runs a closed improver loop and reports pass@1 on Terminal-Bench 2 rising from 69.7 % to 77.0 % in ten iterations, above a human-designed harness at 71.9 %, with the frozen harness transferring to three other model families at +5.1 to +10.1 percentage points and SWE-bench token use down 12 %; ablations localise the gain to tools, middleware and long-term memory. Their design includes decision observability: every edit carries a self-declared prediction verified against the next round's outcomes. Our ledger has no such column, and that omission is the clearest thing this project should copy.

How Do Coding-Agent Harnesses Self-Evolve asks agents to review completed sessions and propose harness changes: 125 proposals from 30 sessions, 24 implemented, 12 evaluated with and without, of which two eliminated the targeted action, one reduced it, four showed no reduction, and some added work. That is the efficacy measurement this report lacks.

Agentic Context Engineering treats context as an evolving artifact accumulated through execution and curation, and Darwin Gödel Machine searches over self-modifications. Both differ from this setting in where discovery happens; the distinction is not claimed as novel.

### 9.2 Compaction and memory

Three benchmarks bracket §7: Compact-Bench with its retention figures, CompAct-Bench with controlled retention ratios, and a study finding that 1 M-context models are insensitive to compaction threshold, which is why our regime-specific result does not generalise upward. A study of stale instruction files supplies the 732-trajectory base rate in §5.5.

### 9.3 Instruction files: an unresolved disagreement

One study finds context files give no general success gain while raising inference cost by over 20 %, concluding they are useful for specifying non-standard practices. Another finds a 28.64 % reduction in median runtime and 16.58 % in output tokens with comparable completion. The two are not necessarily in conflict — one measures success and cost on benchmark issues, the other efficiency on real pull requests — but the disagreement is unresolved, and it bears on §3.3, where our floor file grew fourfold. Our traps are almost entirely non-standard practice: a toolchain not on `PATH`, a gate that does not check what its name implies, a fixture valid only for one program hash. If the first result holds, our file should help exactly where those practices are required and cost tokens elsewhere. That test was not run.

### 9.4 Concurrent work on this exact setting

A retrospective report on small open-weight models doing real coding work documents 4,165 gateway turns, 623 debug jobs and three delegation studies with a fixed frontier parent, and finds that delegation did not consistently reduce frontier-model cost per verified outcome. It is the closest prior work to RQ3 and it constrains what we can claim: the economics of delegation depend on the denominator, and ours is missing.

### 9.5 Silent failures

A longitudinal taxonomy of silent failures in a production agent runtime documents a class of failure whose error signal never reaches a human in actionable form, and finds roughly 70 % of such failures were caught by human observation of the user view rather than by tests or audits. Our §5.4 instance — a documented command that exits 0 having done nothing — belongs to that class, and their finding is a reason not to claim instrumentation would have caught it.

### 9.6 Verified GPU kernels

LARK establishes automated formal verification of LLM-generated GPU kernels against PyTorch references, moving the trust boundary to operator-level semantics defined once per target. Browne, Lee and Salvi verify semantic equivalence, thread safety and race freedom for generated CUDA kernels in Lean and VerCors, including floating-point behaviour.

An LLM producing Lean proofs about GPU kernels is therefore not novel, and is not claimed. What differs here is the target — AMD RDNA4 semantics and a Loom IR kernel set rather than CUDA — and the setting, in which the checker is part of the agent's operating environment rather than a post-hoc validation step.

One observation is offered as such: among the mechanisms that improve an agent's environment, a proof checker is a distinct signal type, because it can dispute the specification rather than the implementation. In this project it found a false index bound that no report, monitor or test in the record produced. Sixteen verified works were searched and no antecedent for that mechanism was found. That is a search, not a literature review, and the observation is offered as a question rather than a priority claim.

## 10. Threats to validity

**n = 1.** One session, one model, one assignment. The failure modes may be specific to this assignment's shape.

**Single operator, single project.** Tasking and measurement were done by one small team, and many measurements are of our own tooling. Where a number could have been flattering, the unflattering version is preferred; where something could not be measured, the report says so.

**Self-reported operational data.** Counts come from the harness's accounting, extracted from the transcript by a script that ships with the package and recomputed rather than copied from a display. Both the harness and the script are ours.

**Uncontrolled comparison.** The friction before-and-after has no control arm, no randomisation, and dispatches that differ in task, model and length. It establishes compliance behaviour, not efficacy.

**Tasking provenance.** Execution was local; the assignment was composed by a remotely hosted orchestrator under human direction.

**Measurement of benefit.** No environmental improvement in this project has been shown to improve anything (§5.6).

**Compaction evidence.** One boundary crossing, consistent with published retention figures, adding nothing to them.

**Economics.** No cost per verified outcome, no hardware amortisation, no priced operator time.

**Verification scope.** Modelled properties of a pinned kernel set; two live binary properties unproved; outside-preservation for the value path not attempted; certificate and regression gate are separate results.

**The anchoring hypothesis.** Its strong form is not supported by the transcripts, and its weak form rests on one hand-checked compaction summary. The correlation reported in §5.7 is unadjusted for task scale, and we believe task scale explains it.

**Reference checking.** All fourteen works were verified by identifier against the arXiv API — title, authors, date and abstract read directly — but the bibliographies of those works were not surveyed, so a related paper that neither we nor they cite may exist.

## 11. What we claim, and what we do not

| we claim | we do not claim |
|---|---|
| A locally hosted 27 B model completed this particular assignment, in 9 h 15 min, with one human message and no remote calls | that local models consistently complete complex engineering assignments |
| The agent operated for over nine hours without steering | that the architecture guarantees autonomous operation |
| Structural compaction supported a 31-boundary session at zero marginal inference cost | that this compactor is superior to other compaction systems |
| An instruction moved friction reporting from 0 of 43 dispatches to 33 of 73, and produced no report in the long session | that friction reporting improves engineering outcomes |
| The agent repaired defective tooling once, in a session where no friction report was produced | that emergent repair is superior to explicit reporting |
| The workflow produced 54 machine-checked theorems within a stated scope, with a two-axiom footprint and an independent replay | that the workflow is superior to conventional GPU kernel development |
| No remote inference was used during execution | that local inference is universally more economical |
| In this project a proof checker refuted a shipped numeric bound that no report, monitor or test in the record caught | that proof checking is a general mechanism for improving agent environments |

The distinction is between documenting what is possible and proving what is optimal. Only the first is attempted.

## 12. Disclosures, data and licensing

**Author accountability.** The author directed the project, composed or approved every assignment prompt, adjudicated the friction ledger, and wrote this report. Measurements were extracted by scripts the author commissioned, over transcripts the author's harness produced. The archive exists so that they can be checked.

**AI assistance.** The code, proofs and much of the documentation were produced by language models under the author's direction, including the model whose session is reported. The extraction scripts, figures and drafting of this report were likewise produced with substantial machine assistance, reviewed by the author. Sections 4.3, 5.2 and 7.2 are generated from the frozen record rather than composed from memory.

**Two artifacts, and their difference.** The pristine engineering record is a frozen archive of 631 files under SHA-256 manifests, held by 17 of 12 and unmodified. The reproducibility package distributed with this report is a sanitized derivative of 96 files, 16 MB, containing the manuscript, both figures, the derived datasets, the extraction scripts, verification logs, configuration, the dispatched-agent definitions, and the complete nine-hour transcript. Every file in it is listed in a `SHA256SUMS` manifest shipped inside the package, and a mapping table records which archive path each file derives from.

**What the package supports.** Recomputing the token, turn, tool-call, compaction and friction figures; regenerating both figures from `timeline-data.json`; inspecting the verification logs; re-deriving the timeline.

**What it does not support.** Rebuilding the proofs: the pinned verifier checkout is excluded, but the patch and base commit that reproduce it are included with a reproduction note. Re-running the model: weights are identified by hash only. Statistical reanalysis: the report contains no inferential statistics.

**Withheld by design.** Model weights (hash only), a 4.1 GB third-party checkout (reproducible from the shipped patch), and the zero-state kernel text, which derives from a commercial package whose licence the project records as unsettled.

**Redaction.** The package replaces private-range IPv4 addresses, hardware serials, PCI bus addresses, device identifiers and absolute home paths. Nothing was removed or truncated; the redaction script ships with it.

**Corrections.** Twenty methodological corrections were made to the project's own claims, recorded with the evidence for each. Among them: a claim that a fact was lost three times across three boundaries where the transcript shows one; an analysis that treated a confidence interval spanning zero as refutation; an axiom statement that misdescribed the project's own allowlist; and a friction dataset whose instruction timestamp carried a local offset against UTC dispatch times, which if read literally would have moved nine dispatches across the boundary. Each was found by a reader of the evidence, not by the project.

## Appendix A. Evidence index

| claim | evidence in the package |
|---|---|
| session statistics (§4.3) | `data/session-stats.json`, recomputed from `transcript/` |
| 54 theorems, 1,975 lines, zero `sorry` | `logs/axiom-audit.txt`, commit `034d07a` |
| certificate VERIFIED in 18.272 s | `logs/certificate-verify.txt` |
| axiom footprints (§2.2) | `logs/axiom-audit.txt`; allowlist in `WaveTheorem/Checks/AxiomAudit.lean` |
| comparator 5/5 | `logs/challenge.txt` |
| gate exit 0 | `logs/cpu-gate.txt` |
| friction 0/43 to 33/73 | `data/friction-events.json`, `data/friction-items.json` |
| boundary crossing (§7.2) | `transcript/`, 15:06:28Z to 15:18:09Z |
| population and split (§3.5) | `data/tokens_by_model.json` |
| refutation of the shipped bound | `WaveTheorem/Campaign/SplitCombine.lean` |
| figures | `figures/make_figs.py`, `figures/timeline-data.json` |

## Appendix B. References

All fourteen works were verified by identifier against the arXiv API on 28 November 2026: title, authors, submission date and abstract read directly.

1. Jiahang Lin, Shichun Liu, Chengjun Pan, Lizhi Lin, et al. Agentic Harness Engineering: Observability-Driven Automatic Evolution of Coding-Agent Harnesses. arXiv:2604.25850, April 2026, revised November 2026. https://arxiv.org/abs/2604.25850

2. Christoph Treude and Sebastian Baltes. How Do Coding-Agent Harnesses Self-Evolve? An Empirical Study of Retrospective Adaptation. arXiv:2610.34938, October 2026. https://arxiv.org/abs/2610.34938

3. Qizheng Zhang, Changran Hu, Shubhangi Upasani, Boyuan Ma, et al. Agentic Context Engineering: Evolving Contexts for Self-Improving Language Models. arXiv:2510.04618, October 2025, revised March 2026. https://arxiv.org/abs/2510.04618

4. Jenny Zhang, Shengran Hu, Cong Lu, Robert Lange, et al. Darwin Gödel Machine: Open-Ended Evolution of Self-Improving Agents. arXiv:2505.22954, May 2025, revised March 2026. https://arxiv.org/abs/2505.22954

5. Ruopei Sun, Jianfeng Cai, Kangwen Zhao, Wengang Zhou, et al. Compact-Bench: Measuring What Context Compaction Costs Long-Horizon Coding Agents. arXiv:2610.31710, October 2026. https://arxiv.org/abs/2610.31710

6. Jiayi Chen, Lizhe Chen, Yujia Chen, Shihan Dou, et al. CompAct-Bench: A Benchmark for Working-Context Compaction in Long-Horizon Agent Tasks. arXiv:2611.25673, November 2026. https://arxiv.org/abs/2611.25673

7. Jeanne Salle, Hardik Bhatnagar, Matthias Bethge, Sahar Abdelnabi, et al. Benchmarks Are Surprisingly Compaction-Friendly. arXiv:2610.31778, October 2026, revised November 2026. https://arxiv.org/abs/2610.31778

8. Tural Mehtiyev, Biruk Tadesse, Lawrence Arkoh, Wesley Assunção. When Instruction Files Go Stale: Documentation Debt and Hidden Cost in Coding Agents. arXiv:2611.09802, November 2026. https://arxiv.org/abs/2611.09802

9. Thibaud Gloaguen, Niels Mündler-Sasahara, Mark Niklas Müller, Veselin Raychev, et al. Evaluating AGENTS.md: Are Repository-Level Context Files Helpful for Coding Agents? arXiv:2602.11988, February 2026, revised September 2026. https://arxiv.org/abs/2602.11988

10. Jai Lal Lulla, Seyedmoein Mohsenimofidi, Matthias Galster, Jie M. Zhang, et al. On the Impact of AGENTS.md Files on the Efficiency of AI Coding Agents. arXiv:2601.20404, January 2026, revised March 2026. https://arxiv.org/abs/2601.20404

11. Wei Wu. When Errors Become Narratives: A Longitudinal Taxonomy of Silent Failures in a Production LLM Agent Runtime. arXiv:2606.14589, June 2026. https://arxiv.org/abs/2606.14589

12. Vaibhav Jain. Beyond Benchmarks: Can Small Open-Weight Models Get Real Coding Work Done? arXiv:2610.34241, October 2026. https://arxiv.org/abs/2610.34241

13. Zixi Zhang, Jiayi Nie, Haoran Wu, et al. LARK: Lean-Assisted Reasoning for LLM-Generated GPU Kernels. arXiv:2611.02028, November 2026. https://arxiv.org/abs/2611.02028

14. Archibald Browne, Eugene Lee, Cristopher Salvi. Proving LLM-Generated GPU Kernels Correct and Safe: Floating-Point Verification in Lean and VerCors. arXiv:2610.24548, October 2026. https://arxiv.org/abs/2610.24548

## Appendix C. Relationship to the first revision

This report supersedes the first revision, which was titled as a case study of one autonomous session and is preserved unchanged as a historical artifact alongside this document.

Changes of substance, all made from the record rather than from judgement about presentation:

| item | first revision | this revision |
|---|---|---|
| friction before/after | 34 of 75 after, 0 of 43 before | 33 of 73 after, 0 of 43 before, with the 116-dispatch counting rule and the timestamp-offset defect stated |
| axiom allowlist | described as excluding `Classical.choice` | allowlist is `propext`, `Classical.choice`, `Quot.sound`; footprints are typically smaller and are reported per theorem |
| package contents | described as the 631-file archive | distinguishes the 631-file frozen archive from the 96-file distributed package, with a manifest in each |
| comparison terminology | natural experiment | uncontrolled observational before-and-after comparison |
| organisation | case study sections | three research questions, with RQ3 added as a framework and its limits stated |
| motivation | brief | local-first adoption argued on iteration cost rather than token price |

The engineering work was not repeated, extended or re-measured for this revision. Every correction is a statement about the existing record.
