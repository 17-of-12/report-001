# Long-Horizon Autonomous Software Engineering with Local Language Models: A Formal Verification Case Study

**Shawn Austin** — 17 of 12 Research — austinsr@17of12.com — draft of 28 November 2026

---

## Abstract

We report a single, fully instrumented case of a locally hosted 27-billion-parameter language model performing sustained autonomous engineering on a formally verified software project. The model ran for 9 h 15 min across 1,577 assistant turns and 31 automatic context compactions, received one human message, made no remote inference calls, and produced 54 machine-checked Lean 4 theorems (1,975 lines, zero `sorry`) that were integrated into a certificate verified in 18.3 s against a three-axiom allowlist. The surrounding six-day project produced 242 theorems, eight verified deployments of a GPU program, and 163 commits, at a metered remote-API cost of $3.95 for the entire study.

We document the environment in which this was achieved: an orchestrator that constructs assignment prompts, a project-wide instruction file carrying accumulated operational knowledge, a friction-reporting protocol with a ledger of 41 adjudicated entries, a three-level empirical ladder that separates "faster" from "unchanged behaviour", and a deployment ledger that pins every artifact hash. We also report where the environment did not work as designed.

Three findings are supported by the evidence and are stated at their measured strength. Friction reporting can be induced in a population of dispatched agents (0 of 43 dispatches before the instruction existed, 34 of 75 after). The same protocol produced no report at all in the nine-hour single-assignment session, whose own closing requirement was a friction section, while that session repaired a defective tool in passing. And a Lean proof refuted a numeric bound that a deployed kernel had been assuming, a defect that no reporting or monitoring mechanism in the record produced. We do not claim that this workflow, its environment, or local inference is superior to any alternative; no comparison against an alternative was run.

We situate the work against recent literature that has established the general principle this project set out to test with stronger designs than ours, and we confine our claims to what a single well-instrumented case can bear.

## 1. Introduction

This paper documents what happened, how it was achieved, and what another engineering team can take from it. It is a case study, not a controlled experiment. The distinction governs the text: a causal statement here describes a mechanism we built or an observation we made, never a claim that a variation would have produced a different outcome.

### 1.1 The result

A locally hosted 27 B model, weights hashed and unchanged, was given a five-step assignment that required it to complete the value half of a pre-existing formal certificate, integrate it into a generator, update a machine-readable claim manifest, regenerate a release patch, and pass the project's verification gate. It completed all five steps without human intervention in 9 h 15 min. The certificate verified on a single attempt in 18.272 s. The new theorem depends on exactly two axioms, `propext` and `Quot.sound`. An independent challenge comparator passed 5 of 5 checks, a patch applied cleanly to a pristine upstream base, 92 + 22 + 58 regression tests passed, and the offline verification gate exited 0.

No remote model was called during execution.

### 1.2 The setting

The project, WaveTheorem, is a proof-guided GPU kernel engineering effort. Loom IR kernels compiled for AMD RDNA4 hardware are verified against a fixed set of obligations in Lean 4 before deployment, and every deployment is recorded with artifact hashes in a ledger. The verification authority is deliberately narrow: it covers modelled address bounds, race freedom, exactly-once coverage and outside-preservation over a pinned kernel set, and it does not cover compiled machine code. Empirical equivalence is separated into a three-level ladder, and the physical card remains the only authority on speed.

That narrowness is what makes the case measurable. A proof checks or it does not, and a checker cannot be argued into agreement.

### 1.3 Contributions

1. An account of the architecture of an autonomous engineering environment that ran for six days and produced a verifiable artifact set (§3).
2. A complete, timestamped record of one nine-hour autonomous session, including its failures, its compactions, and the exact scope of what it proved (§4).
3. A dataset of environmental improvements with a natural experiment inside it, in which an instruction introduced mid-project moved friction reporting from 0 % to 45 % of dispatches and then failed entirely in the long single-assignment session (§5).
4. A measured account of context management across 31 compactions, including one documented boundary crossing where a tactical fact did not survive (§6).
5. An operational-economics record for a fully local workflow with metered cost of zero (§7).
6. A positioning against literature that already covers the general claim, so that readers can see what is specific to this case (§8).

### 1.4 What this paper is not

It is not a benchmark and it does not compare architectures. It is not a claim that small models are sufficient for engineering in general. It is not a demonstration that the environment caused the outcome: no arm without the environment was run. It does not assert novelty for the general idea that improving an agent's environment raises its effective capability, which is published with stronger evidence than we could add (§8).

## 2. The verification problem

### 2.1 Why formal verification

GPU kernels are written in a low-level, hardware-specific style and are typically validated by testing on representative inputs. Testing provides evidence, not a guarantee, and the gap matters most where kernels are optimised: an index transformation that is correct for one tile geometry and wrong by a constant for another passes every test whose shapes happen to be forgiving.

The defect described in §2.4 is of this kind, with a qualification worth stating precisely. A *false index bound* is a mathematical fact about the arithmetic, and it is what the proof establishes: the assumed quantity is not an upper bound for the configuration the kernel is launched with. Whether that false bound produces an out-of-bounds memory access on the device is a separate, empirical question, which this project did not demonstrate. The proof shows the assumption is false; the consequence for a given launch is a matter for the memory model and the hardware.

### 2.2 The certificate structure

A kernel enters the verifier with a bundle: the kernel text, a manifest of obligations, and the facts the kernel is allowed to assume. The certificate discharges, for a pinned kernel set, four obligation families: address bounds (every access lies inside the declared region), race freedom (no two work-items write the same location without an ordering constraint), exactly-once coverage (every output element is written exactly once per level), and outside-preservation (state outside the declared region is unchanged).

Each obligation is a Lean theorem. The project enforces a three-axiom allowlist over the whole certificate, so a proof cannot introduce `Classical.choice` or an unlisted axiom. An audit file lists the declarations whose axiom footprints are checked at build time: 217 declarations are audited, and 25 helper lemmas (congruence, `simp` support, alignment monotonicity, device constants) are not. That gap is recorded in the project's own documentation.

A second checker, `nanoda`, re-verifies an exported proof term independently, with a mandatory sabotage control: a deliberately corrupted certificate must be refused, or the run is declared invalid. An independent checker that agrees with everything is not an independent checker.

### 2.3 The empirical ladder

Proving that a kernel computes the right function does not prove that it is faster, and proving exact-arithmetic equivalence does not prove floating-point equivalence on the deployed device. The project therefore separates three levels: L1 (behavioural equivalence on captured inputs), L2 (distributional agreement across a workload), and L3 (long-run soak stability). Each has its own acceptance rule, and a deployment requires the level appropriate to the change.

The card is the only authority on speed. The emulator reports per-dispatch workgroup counts and instruction mixes but not cycles; wall-clock comparisons across days drift by up to 5 %; repeated measurements of the same arm within a session can differ by 2.5 %. A 1–3 % improvement therefore requires at least sixteen adjacent paired runs, and a single-arm measurement taken across days is not evidence.

### 2.4 The one thing the checker found

The project's strongest individual result is a refutation. A deployed kernel's `index.assume` bound was `2097216`. For the shipped tile configuration, the correct bound is `2097407`, and the violation is a 191-wide band rather than a point: `chunk1_assume_bound_refuted` proves the deployed value false, and `chunk1_bound_violated` exhibits the violating range.

The kernel was correct with respect to its stated assumption, and the assumption was wrong. Nothing in the deployment pipeline reported the discrepancy, because from the pipeline's point of view nothing was inconsistent: every dispatch succeeded, every test passed, and the artifact hash matched the ledger. This is the case referred to in §5 and §10, and it is the sharpest difference we can point to between a proof checker and the other mechanisms in our record.

## 3. Architecture of the autonomous environment

FIGURE:figs/fig1-architecture.pdf|The executed path and its feedback loops. Solid arrows are the execution path for the session of §4; dashed arrows are the feedback loops that produced environmental change over the six-day project.

### 3.1 The three trees and one card

Engineering ran across a proof tree (Lean 4, core-only: `ring`, `norm_num`, `by_contra` unavailable), a GPU-program tree, and a pinned third-party verifier checkout with its own toolchain. One GPU on a shared production host was ours: an R9700 with a device serial, running a serving unit that we were permitted to stop, re-point at a scratch program, and restore. The rules governing that host are in the project floor file, and they are the reason a six-day project did not become an outage on someone else's machine.

### 3.2 The orchestrator

Assignment construction was done by an orchestrator, in practice a remotely hosted frontier model directed by a human operator. This is the division we call externally tasked, locally executed autonomous engineering, and it is worth stating precisely, because labour and judgement have different provenances.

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

A human engineering organisation works this way when a principal scopes an assignment and staff execute it. The evidence supports execution autonomy, and we use the word in that sense only.

Assignment prompts followed a fixed structure: facts given (so the agent does not spend turns rediscovering a path or a hash), command chains to copy, numbered steps with the check for each, acceptance criteria stated as commands whose output must be pasted, boundaries (which hosts, which files, what counts as a legitimate retraction), and a required report format. Context is cheap; an agent that has to rediscover a hash has already cost more than the handoff would have spent.

### 3.3 The floor file

`AGENTS.md` is the project's instruction file: read every session, holding the layout of the trees, the pinned artifact identities, the command chains, the facts an agent would otherwise spend turns grepping for, the numbered traps that have already cost someone a day, and the rules of engagement.

It began at 8,853 bytes with 10 numbered items and ended the six-day window at 33,146 bytes with 36 numbered items. That growth is the object of study in §5 and §8.3: an environment that accumulated operational knowledge, in a form whose effectiveness the literature currently disputes.

### 3.4 Gates, and the difference between a gate and a report

Three offline mechanisms run on every change: the CPU-only verification gate, which builds the proofs, runs the axiom audit, performs the independent `nanoda` check with its sabotage control, re-checks one specific certificate (slot-copy-reduced) when the pinned checkout is present, compares the live deployment hash against the ledger, and verifies patch completeness; a patch-completeness check with five required sites; and the deployment-ledger check.

A gate stops work; a report becomes a line in a document. Most of the durable improvements in §5 are former reports promoted to gates, and that promotion is the most reliable environmental change in the record.

One scope note matters for §4: the zero-state value certificate is not among the certificates the gate re-checks. It was verified by its own verifier invocation, and the gate's success and the certificate's success are two separate results that this paper reports separately.

### 3.5 The worker fleet

Execution ran on local servers: a 27 B model on two R9700s with several batched slots, a 62 GB single-file model on a unified-memory APU, a 35 B mixture-of-experts on a second APU, and a small model used only for compaction. Subagent dispatch was host-aware, with queuing rather than contention: parallel investigators on the multi-slot host, single-slot hosts reserved for work that fits one stream.

Of the 5,533 assistant turns in the engineering record, 4,057 (73.3 %) ran on local models and 1,476 (26.7 %) on remote ones. All compaction and observational-memory work ran locally at zero marginal cost.

### 3.6 Relationship to the broader platform

WaveTheorem is an application of a larger autonomous engineering platform. The distinction matters for reading this paper: the environment described here was assembled for this project, and some of the platform's other components were not involved in the documented session.

| platform component | purpose | used in the session of §4 |
|---|---|---|
| orchestration and dispatch | assignment formulation, delegation, host-aware queuing | yes, for tasking |
| local inference fleet | sustained engineering execution at zero marginal API cost | yes |
| context management and compaction | sessions beyond the native context window | yes, 31 times |
| observational memory | accumulation of operational knowledge across sessions | yes, as a compaction input |
| friction reporting and ledger | identification and adjudication of environmental limits | instruction present, no report produced |
| verification tooling | independent assessment of engineering artifacts | yes |
| retrieval and reranking over historical experience | selection of relevant prior work for a new assignment | not used in this session |
| job-type classification | routing assignments by kind across projects | not used in this session |

The last two rows are capabilities of the platform, not components of the reported result, and no claim in this paper depends on them.

## 4. The completed session

### 4.1 The assignment

The session began at 2026-11-28T11:51:42.435Z with a single human message containing a five-step assignment: complete the value half of a zero-state certificate by defining the extraction function and proving it equal to the specification for the pinned demonstration shape; render the theorem into the certificate generator; update the claim manifest so that only what is proved is claimed, and mark the outside-preservation obligation as not attempted; regenerate the release patch and re-prove it from a pristine base; run the full gate. The report was to end with a friction section.

### 4.2 What it did, in order

| stage | outcome | evidence |
|---|---|---|
| 1. value module | 1,975 lines, 54 theorems, zero `sorry`, 10 staged commits | clean build, axiom audit |
| 2. nine-lemma ladder to `extract = spec` | proved for the pinned shape | `#print axioms` |
| 3b. rendering theorem `value_matches_spec` | landed in the generator | commit `079e1c0` |
| 6c. certificate regenerated, claim flipped | patch re-proved | commit `03683fe` |
| proof bound to the obligation | obligation now discharged by the theorem | commit `034d07a` |
| lint correction | clean tree | commit `1e12ac5` |
| final. certificate and gate | `lark verify` VERIFIED in 18.272 s; `lark check` clean; comparator 5/5; outer gate exit 0 | commit `0f008a8` |

The design note specified that the value half should add O(1) kernel work rather than evaluating the state directly. The agent followed that route, which is why an integration adding 54 theorems and 1,975 lines of proof moved certificate verification time from 18.6 s to 18.272 s, within noise of the prior structural certificate.

Two results in the table are distinct and are reported as such. The **certificate verification** is `lark verify` on the zero-state certificate, run by the session's own verifier invocation. The **regression gate** is the project's CPU-only check, which builds proofs, audits axioms, re-checks a different certificate, and exits 0. Neither result implies the other, and neither is a statement about compiled machine code.

### 4.3 The axiom footprint

`value_matches_spec` depends on `[propext, Quot.sound]`: two axioms, no `Classical.choice`. Of the certificate's declarations this is the cleanest footprint in the project. It is reported because an unqualified "verified" would be misleading: the theorem holds relative to those two axioms, its own definitions, and the modelling assumptions of the kernel semantics.

### 4.4 Statistics, from the transcript

| metric | value |
|---|---|
| start to end | 11:51:42.435Z to 21:06:50.910Z |
| runtime | 33,308.475 s = **9 h 15 min 08 s** |
| assistant turns | 1,577 |
| messages | 3,170 |
| input / output / cached-read tokens | 7,445,162 / 2,242,005 / 145,668,416 |
| reasoning tokens | 1,773,868 (79.1 % of output) |
| peak context | 144,686 tokens |
| context compactions | 31 |
| tool calls | 1,591 (1,383 shell, 142 read, 51 edit, 9 write, 5 ls, 1 recall) |
| human messages | 1 (the assignment); zero steering messages |
| subagent invocations | 0 |
| remote inference calls | 0 |
| metered inference cost | **$0** |

The model was Qwen 3.8 27B, IQ8R (`w8a8_fwht128`, int8 trunk with Hadamard rotation), weights 30,876,340,224 B with SHA-256 recorded, served by `radiance` 2.2.0 at a pinned container digest, tensor-parallel over two R9700s, six sequence slots, 200 k context, int8 KV cache.

### 4.5 Scope of what was proved

The certificate establishes, for a pinned kernel set, bounds, race freedom, exactly-once coverage, and outside-preservation. The value theorem establishes that the specified extraction function equals the specification for one pinned demonstration shape. Outside-preservation for the value path remains `not_attempted` and is declared as such in the manifest. Nothing in the certificate is a statement about compiled machine code, and the project's deployment rule requires empirical evidence at L2/L3 before any card change is attributed to a proof.

Two properties of the deployed kernels have no theorem at all: the ring-buffer modulo structure and endianness. Both are live properties of the binary, covered only by measurement.

### 4.6 Where it struggled

The session was not a straight line. Nine builds failed before the ladder's fourth lemma landed. A `simp` made no progress and was replaced with an explicit rewrite. A coercion defaulted to `Nat` where `Int` was needed. A line break before a `.foldl` operator changed the parse. And one environment fact, that the toolchain is not on `PATH`, was established, used, and then re-established after a compaction boundary (§6.2).

Of the 1,591 tool results, 351 (22.1 %) contain a Lean or shell failure diagnostic, under a pattern matching line-initial `error:`, "command not found", "made no progress", "unknown identifier or constant", "type mismatch", "failed to synthesize", "unsolved goals", or "No such file". The harness's own `isError` flag marks only 36 of them, which is why failures are counted from diagnostics rather than from flags. A ratio near one in five is normal for this work, and it is part of the case: the cost of autonomy is not the absence of failure, it is failures that are cheap to detect and cheap to correct.

## 5. Environmental improvement: reports and repairs

### 5.1 The protocol

Seventeen hours into the six-day project, the floor file gained a section requiring every agent to end its report with a friction section: unclear or contradictory directions, tool defaults that surprised it, tooling it needed and did not have. The orchestrator adjudicated each item, recorded the decision in a ledger, and folded accepted items back into the environment before the next dispatch. The rule stated that a friction line is a required deliverable, not a complaint box.

### 5.2 The natural experiment

The instruction landed mid-project, which produces a before-and-after comparison across 118 subagent dispatches.

| window | dispatches | with a friction section |
|---|---|---|
| before the instruction | 43 | 0 (0 %) |
| after | 75 | 34 (45 %) |

Sixty-nine items were collected. Agents classified 35 of them themselves (16 missing tooling, 8 misleading default, 6 unclear direction, 5 prompt defect); the other 34 arrived as narrative prose. Sixteen items are traceable to a specific change on disk: a counter-extraction tool, three generations of a kernel line index, a fixture-provenance gate that now refuses an out-of-bounds case before the card is touched, deploy-script refusal paths, and a measurement-methodology repair that invalidated a class of earlier benchmark numbers.

The zero-to-routine transition is a behavioural observation about instruction-following, not a capability claim, and we report it as such.

### 5.3 The failure of the same protocol in the long session

The nine-hour session's assignment required a friction section at the end of its report. It produced none.

This is not refusal. A possible explanation, consistent with the transcript but not established by it, is that the session never reached a reporting boundary the instruction could catch: the mechanism works per dispatch, and a nine-hour single-assignment session has one boundary, at the end, after 31 compactions. Another plausible contribution is priority: at the end of a long task, closing out the deliverable may simply outrank a housekeeping section. We did not run the intervention that would separate these, and both remain hypotheses.

The absence was verified mechanically. Searching the transcript for the section header returns hits only in the system prompt, the assignment text, and compaction records carrying the instruction's own wording. No assistant message contains a friction report.

The contrast with §5.2 is the useful part: the protocol works in a population of short dispatches, each ending in a report, and did not fire in the nine-hour session, which is the regime where accumulated environmental knowledge would be most valuable.

### 5.4 The repair that happened instead

In the final hour the same session noticed, while reading its own tooling, that `python/wavetheorem/challenge.py` had no `__main__` guard. The invocation documented in the package README imported the module, defined its functions, and exited 0 having done nothing: a silent no-op that had been believed for weeks. The agent fixed it, mentioned it in an incidental-fix paragraph, and subsequent agents inherit the repair.

This is a second mechanism: an agent discovers and repairs a defect mid-task, with no reporting slot and no adjudication. One instance, in one session.

### 5.5 A related observation, and its limits

An independent study of stale instruction files analysed 732 agent trajectories and found that agents generally recovered from immediate failures but none repaired the underlying instruction file (reference 8). Our single repair invites comparison, and the comparison should be made carefully, because the two behaviours are adjacent rather than the same.

Their agents were circumventing a stale instruction, where working around the obstacle is the correct move and repairing a documentation file is outside the task. Our agent hit a broken tool whose repair bore on its own assignment: the fifth step required the gate to pass, and the gate's comparator was the failing part. The two observations are consistent with a common account, that agents repair what lies inside their declared scope and route around what does not, and neither study was designed to test it.

We state that account as a hypothesis: repair happens when the defect lies inside the agent's declared scope, and not otherwise. It is falsifiable and it is a better target for future work than "emergent repair exists".

### 5.6 What the ledger cannot tell us

Forty-one ledger rows record what changed and why. None records what the change was expected to do, and none records whether it did it. We cannot therefore say that any of the sixteen attributable improvements improved anything: only that they were made, that they addressed a reported obstacle, and that the environment they produced is the one the nine-hour session ran in.

That is a defect in our own instrumentation, and it is worth naming in a paper about environmental improvement. A companion study that did run the with-and-without evaluation found 3 of 7 changes efficacious, 1 partially, 4 with no effect, and some that added work (reference 2). Our 16 unattributed rows should be read against that figure.

## 6. Context management across 31 compactions

FIGURE:figs/fig2-timeline.pdf|Tool activity in ten-minute buckets across the nine-hour session. Grey lines mark compaction boundaries, green labels mark commits by stage, and the lower row shows the distribution of the 31 compactions.

### 6.1 The compactor

Compaction is structural and local: a small observer model records observations as the session grows, a reflector consolidates them, a dropper evicts under pool pressure, and the compaction itself is algorithmic rather than a summarisation call. At the harness's declared window and reserve, compaction fires near 143.6 k tokens; the session's peak was 144,686. Thirty-one boundaries over nine hours, at zero marginal inference cost, because all three workers are local.

### 6.2 One boundary crossing, documented

This is the whole of our evidence for knowledge loss, and it is one event, not a rate.

The absolute toolchain path was established at 15:06:31Z, three seconds after a bare `lake` invocation failed, and was in use at 15:06:38Z and 15:06:42Z. Compaction 13 fired at 15:17:01.915Z. The bare invocation returned at 15:17:56Z and again at 15:18:00Z; the path was re-derived at 15:18:09Z by a `which lake` probe.

One boundary, two failed tool calls four seconds apart, 68 seconds of recovery. The recovery was cheap because a cheap probe existed, which is a property of the environment as much as of the compactor.

We earlier described this as a fact lost three times across 31 compactions. The transcript does not support that description, and the correction is recorded in the project's own corrections log.

### 6.3 The retention asymmetry

Across 29 successful resumptions, strategic knowledge survived: the objective, the plan, the level of the design table, the progress through the proof, and the permitted axiom set. Tactical knowledge was re-derived: the toolchain path once, the renderer source location repeatedly (`docs/35` appears 104 times in the session's tool calls), and constants already checked.

Documented traps were not re-derived; they were re-read. `AGENTS.md` was referenced 202 times and the ledger `docs/21` 66 times. That is the appropriate behaviour for a file-resident fact, and it also means trap retention cannot be measured in this record: a fact that is re-read cannot be observed to be lost.

### 6.4 How this compares

Compaction retention has been measured elsewhere. Compact-Bench reports that LLM-generated summaries retain at most 16.0 % of recurring details, against 79.1 % for mechanical extraction, and that first-boundary production summaries retain 15.7 % (reference 5). Our boundary crossing is an instance of that figure rather than a new measurement.

Two further results bound what our observation can mean. A study of five compaction strategies across three frontier models found that for 1 M-context models the compaction threshold did not measurably affect task performance, and that no method outperformed default self-summarisation (reference 7). Our regime is the opposite corner: a 27 B model, a 143 k trigger, 31 boundaries in nine hours, and a workload where a re-derived constant costs a build cycle. Any claim we make is conditional on that regime.

## 7. Operational economics

### 7.1 The direct numbers

The nine-hour session cost **$0** in metered inference. The six-day study cost **$3.95** in remote API charges. The components, from per-model token counts against published prices: a flash-tier model at $0.30 per million input, $1.20 per million output and $0.006 per million cached-read tokens gives $0.3555 + $0.8844 + $0.9945 = $2.2344 for 738 turns (1.185 M input, 737 k output, 165.75 M cached reads); a pro-tier model at $1.32, $3.96 and $0.044 gives $0.4237 + $0.6059 + $0.6864 = $1.7160 for 165 turns (0.321 M input, 153 k output, 15.60 M cached reads). The total is $3.9504, reported as $3.95. The two components round independently to $2.24 and $1.72, whose sum is $3.96; the discrepancy is rounding in the presentation, not in the arithmetic.

Electricity for local inference over the study is approximately 13.6 kWh, about $1.63 at local rates.

### 7.2 What those numbers do not include

Hardware. Two R9700-class accelerators and two unified-memory APUs are capital, and at any realistic amortisation the per-hour cost of the local fleet exceeds $0 by a wide margin. Operator time is a dominant input and is not priced here: 91 human turns in the main engineering session, 159 across all sessions if dispatched task prompts are counted as well. The compaction workers are local, so they are $0 in the same sense the main session is: no marginal charge, full capital cost.

A recent experience report on small open-weight models doing real coding work found that delegating to a local worker did not consistently reduce frontier-model cost when measured per verified successful outcome (reference 12). That is the right denominator, and our record does not have it. We can state the metered cost of a successful nine-hour session and the completion rate of autonomous assignments; we cannot state a cost per verified outcome across a comparable task distribution, and we do not.

### 7.3 What the economics do support

Two statements survive the caveats. First, the marginal API cost of iteration is zero, and iteration is what this work consists of: nine failed builds before a lemma landed incurred no per-token charge. Iteration still consumes electricity, hardware time and wall-clock, and on a shared host it consumes capacity that other work cannot use. Second, a fixed-weight model plus a mature environment is a capital-good arrangement rather than a per-token one: the environment is reusable, the weights are reusable, and the recurring cost is electricity and depreciation.

Both are properties of this deployment. A team with a generous API budget and no local hardware is not obviously worse off, and this paper does not argue that it is.

## 8. Related work

The general principle this project was built to test, that an agent's effective capability can be raised without changing its weights by improving the environment around it, is published, measured and ablated. Our contribution is the case, and this section states where it sits.

### 8.1 Environmental and harness improvement

Agentic Harness Engineering runs a closed improver loop over an agent harness and reports pass@1 on Terminal-Bench 2 rising from 69.7 % to 77.0 % in ten iterations, above a human-designed harness at 71.9 %, with the frozen harness transferring to three other model families at +5.1 to +10.1 percentage points and SWE-bench token use down 12 %; ablations localise the gain to tools, middleware and long-term memory (reference 1). Their design includes decision observability, in which every edit carries a self-declared prediction verified against the next round's outcomes. Our ledger has no such column, and that omission is the clearest thing this project should copy.

How Do Coding-Agent Harnesses Self-Evolve asks agents to review completed sessions and propose harness changes: 125 proposals from 30 sessions, 24 implemented, 12 evaluated with and without on later tasks, of which two eliminated the targeted action, one reduced it, four showed no reduction, and some added work (reference 2). That is the efficacy measurement our §5.6 lacks, on a different population.

Agentic Context Engineering treats context as an evolving artifact accumulated through execution and curation (reference 3), and Darwin Gödel Machine searches over self-modifications (reference 4). Both differ from our setting in where discovery happens; we do not claim the distinction is novel.

### 8.2 Compaction and memory

Three benchmarks bracket §6: Compact-Bench with its retention figures (reference 5), CompAct-Bench with controlled retention ratios (reference 6), and a study finding that 1 M-context models are insensitive to compaction threshold (reference 7), which is why our regime-specific result does not generalise upward. A study of stale instruction files supplies the 732-trajectory base rate discussed in §5.5 (reference 8).

### 8.3 Instruction files: an unresolved disagreement

Two 2026 studies reach different conclusions about repository instruction files. One finds that context files do not generally improve task success while increasing inference cost by over 20 %, and concludes they are useful for specifying non-standard coding practices (reference 9). The other finds a 28.64 % reduction in median runtime and a 16.58 % reduction in output tokens with comparable task completion (reference 10).

The two are not necessarily in conflict: one measures task success and cost on benchmark issues, the other measures efficiency on real pull requests. The disagreement is unresolved, and it bears on §3.3, where our floor file grew by a factor of four during the window. Our traps are almost entirely non-standard practice, a toolchain not on `PATH`, a gate that does not check what its name implies, a fixture valid only for one program hash. If the first study's conclusion is right, our file should help exactly on tasks that require those practices and cost tokens everywhere else. We did not run the experiment that would settle this for our workload.

### 8.4 Silent failures

A longitudinal taxonomy of silent failures in a production agent runtime documents a class of failure whose error signal never reaches a human in actionable form, and finds that roughly 70 % of such failures were caught by human observation of the user view rather than by tests or audits (reference 11). Our §5.4 instance, a documented command that exits 0 having done nothing, belongs to that class, and their finding is a reason not to claim that instrumentation would have caught it.

### 8.5 Verified GPU kernels

LARK establishes automated formal verification of LLM-generated GPU kernels against PyTorch references, moving the trust boundary to operator-level semantics defined once per target (reference 13). Browne, Lee and Salvi verify semantic equivalence, thread safety and race freedom for generated CUDA kernels in Lean and VerCors, including floating-point behaviour (reference 14).

An LLM producing Lean proofs about GPU kernels is therefore not a novel claim, and we do not make it. What differs here is the target, AMD RDNA4 semantics and a Loom IR kernel set rather than CUDA, and the setting, in which the proof checker is part of the agent's operating environment rather than a post-hoc validation step.

### 8.6 What remains unclaimed

One observation, offered as such: a proof checker is a distinct signal type among mechanisms that improve an agent's environment. The mechanisms in the literature are driven by task outcomes, agent self-review, retention metrics, test suites, or human observation. In this project the proof checker found a defect that the other mechanisms did not find: the false index bound of §2.4, which no report, monitor or test in our record produced.

We searched 16 verification-verified works and found no antecedent for that mechanism. That is a search, not a literature review, and we present the observation as a question for others rather than a claim of priority.

## 9. Threats to validity

**n = 1.** One session, one model, one assignment. Everything in §4 describes a single run, and the failure modes observed may be specific to this assignment's shape.

**Single operator, single project.** Both the assignment construction and the measurement were done by one small team, and many measurements are of our own tooling. Where a number could have been flattering we have preferred the unflattering version; where something could not be measured we say so.

**Self-reported operational data.** Token, turn and tool counts come from the harness's own accounting. They were extracted from the transcript with a script, whose source ships with the archive, and recomputed rather than copied from a display, but both the harness and the script are ours.

**Tasking provenance.** Execution was local; the assignment was composed by a remotely hosted orchestrator under human direction. A study counting this as fully local would misreport it, and §3.2 states the division explicitly.

**Measurement of benefit.** We do not show that any environmental improvement improved anything (§5.6). Claims of the form "the environment made this possible" are not supported by this design.

**Compaction evidence.** §6.2 is a single boundary crossing with timestamps. It is consistent with published retention figures and does not add to them.

**Economics.** No cost per verified outcome (§7.2), no hardware amortisation, no priced operator time.

**Verification scope.** The certificate covers modelled properties of a pinned kernel set. Two live properties of the deployed binaries have no theorem. Outside-preservation for the value path is not attempted. The certificate and the regression gate are separate results (§4.2).

## 10. What we claim, and what we do not

| we claim | we do not claim |
|---|---|
| A locally hosted 27 B model completed this particular assignment, in 9 h 15 min, with one human message and no remote calls | that local models consistently complete complex engineering assignments |
| The agent operated for over nine hours without human steering | that the architecture guarantees autonomous operation |
| Structural compaction supported a 31-boundary session at zero marginal inference cost | that this compactor is superior to other compaction systems |
| The agent repaired defective tooling once, in a session where no friction report was produced | that emergent repair is superior to explicit friction reporting |
| The workflow produced 54 machine-checked theorems within a stated scope, with a two-axiom footprint and an independent replay | that the workflow is superior to conventional GPU kernel development |
| No remote inference was used during execution | that local inference is universally more economical |
| In this project a proof checker refuted a shipped numeric bound that no report, monitor or test in the record caught | that proof checking is a general mechanism for improving agent environments |

The distinction throughout is between documenting what is possible and proving what is optimal. Only the first is attempted.

## 11. Disclosures, data and licensing

**Author accountability.** The author directed the project, composed or approved every assignment prompt, adjudicated the friction ledger, and wrote this paper. The measurements were extracted by scripts the author commissioned, run over transcripts the author's harness produced. The reader should weight the numbers accordingly: they are ours, and the archive exists so that they can be checked.

**AI assistance in preparation.** The code, proofs and much of the documentation described here were produced by language models under the author's direction, including the model whose session is reported. The extraction scripts, the figures, and the drafting of this paper were likewise produced with substantial machine assistance, reviewed by the author. Sections 4.4, 5.2 and 6.2 are generated from the frozen record rather than composed from memory, which is the reason they carry exact figures.

**Data availability.** A frozen archive accompanies this paper: 631 files under SHA-256 manifests, containing the session transcripts, source trees, verification logs, git history, the friction dataset and its categorisation, harness configuration, and the assignment prompt. The nine-hour session's complete transcript is in `casestudy/qwen-final/transcript/`; the copy under `raw-evidence/subagents/` was taken twenty minutes before the session ended and is 52 turns short, which is recorded rather than silently repaired.

**Withheld by design.** Model weights are identified by hash only. A 4.1 GB third-party verifier checkout is not included; it is reproducible from the shipped patch and base commit. The zero-state kernel text derives from a commercial model package whose licence the project records as unsettled, and it is not distributed.

**Redaction.** The archive contains internal hostnames and one hardware serial. A redaction script ships with it and refuses to overwrite an existing output directory.

**Immutability.** The engineering record was frozen at the session's own completion report and has not been edited since. Correction and analysis documents, including this paper, live outside it.

**Corrections.** Sixteen methodological corrections were made to our own claims during review, recorded with the evidence that forced each. Two bear directly on §5 and §6: an earlier draft of §6.2 claimed a fact was lost three times across three boundaries, where the transcript shows one boundary and two failed calls; and an earlier analysis treated a confidence interval spanning zero as refutation, which at these sample sizes would have converted real effects into false negatives.

## 12. Lessons for practice

Five practices, each with its evidence in this paper, and each cheap to copy. They are recommendations drawn from one project's experience, not findings that generalise without testing.

**Write the floor file, and let it grow from incidents.** Every trap in our 36-item list cost someone a day, and the file is where that cost is paid once. The literature on such files is split (§8.3), so measure the effect on your own workload before trusting it.

**Promote reports to gates.** An obstacle that is reported becomes advice; an obstacle that is checked becomes a constraint. Most durable improvements in our record are former reports that became gates (§3.4).

**Give every improvement a prediction and a verdict.** Our ledger records what changed and why, and cannot say whether it worked (§5.6). Add the decision-observability column from the harness-engineering literature before your ledger has 41 rows in it.

**Expect a reporting protocol to fail in long sessions.** A friction requirement works per dispatch and did not fire in a nine-hour run (§5.3). If your work is long-horizon, report at transitions, each verification failure or each restore, rather than at the end.

**Put facts in files, not in messages.** A message-resident fact is at the mercy of every compaction; a file-resident fact is re-read by an agent that needs it (§6.3). The cost is re-reads, which is measurable and small; the alternative costs a re-derived constant at the worst moment.

## 13. Conclusion

A locally hosted 27 B model, with weights that never changed, completed a nine-hour formal engineering assignment end to end and left behind 54 machine-checked theorems, a certificate that verifies in eighteen seconds, a patch that reproduces from a pristine base, and a gate that exits zero. It did so with one human message, no remote inference, and no metered cost.

That is worth documenting, and it is not worth overstating. The general mechanism, an environment that improves while the model does not, belongs to the literature, which has measured it more rigorously than this project could. What this case adds is detail the literature does not have: a nine-hour session's full transcript; the batch of proofs and the exact scope in which they hold; a reporting protocol that works in short dispatches and did not fire in a long one; one repair against a documented base rate; and a proof that refuted a shipped numeric bound.

The next step is more case studies, held to the same evidentiary standard, and the discipline of publishing what the record contains.

## Appendix A. Evidence index

| claim | evidence in the archive |
|---|---|
| nine-hour session statistics (§4.4) | `casestudy/qwen-final/session-stats.json`, extracted from the full transcript |
| 54 theorems, 1,975 lines, zero `sorry` | `qwen-final/artifacts/lean`, commit `034d07a` |
| certificate VERIFIED in 18.272 s | `qwen-final/logs/certificate-verify.txt` |
| axiom footprint `propext, Quot.sound` | `qwen-final/logs/axiom-audit.txt` |
| comparator 5/5 | `qwen-final/logs/challenge.txt` |
| gate exit 0 | `casestudy/logs/cpu-gate.txt` |
| patch reproduces from base | `qwen-final/git`, `third_party/lark-patch/` |
| friction 0/43 to 34/75, 69 items | `casestudy/friction-events.json`, `friction-items.json` |
| boundary crossing timestamps (§6.2) | `qwen-final/transcript/`, 15:06:28Z to 15:18:09Z |
| population and split (§3.5) | `casestudy/tokens_by_model.json`, recomputed per §3.5 rule |
| refutation of the shipped bound | `WaveTheorem/Campaign/SplitCombine.lean` |
| figures | `casestudy/make_figs.py`, `casestudy/timeline-data.json` |

## Appendix B. References

All fourteen works below were verified by identifier against the arXiv API on 28 November 2026: title, authors, submission date and abstract read directly. Bibliographic details follow the arXiv record.

1. Jiahang Lin, Shichun Liu, Chengjun Pan, Lizhi Lin, et al. Agentic Harness Engineering: Observability-Driven Automatic Evolution of Coding-Agent Harnesses. arXiv:2604.25850, submitted 28 April 2026, revised 22 November 2026. https://arxiv.org/abs/2604.25850

2. Christoph Treude and Sebastian Baltes. How Do Coding-Agent Harnesses Self-Evolve? An Empirical Study of Retrospective Adaptation. arXiv:2610.34938, 26 October 2026. https://arxiv.org/abs/2610.34938

3. Qizheng Zhang, Changran Hu, Shubhangi Upasani, Boyuan Ma, et al. Agentic Context Engineering: Evolving Contexts for Self-Improving Language Models. arXiv:2510.04618, 6 October 2025, revised 29 March 2026. https://arxiv.org/abs/2510.04618

4. Jenny Zhang, Shengran Hu, Cong Lu, Robert Lange, et al. Darwin Gödel Machine: Open-Ended Evolution of Self-Improving Agents. arXiv:2505.22954, 29 May 2025, revised 12 March 2026. https://arxiv.org/abs/2505.22954

5. Ruopei Sun, Jianfeng Cai, Kangwen Zhao, Wengang Zhou, et al. Compact-Bench: Measuring What Context Compaction Costs Long-Horizon Coding Agents. arXiv:2610.31710, 22 October 2026, revised 28 October 2026. https://arxiv.org/abs/2610.31710

6. Jiayi Chen, Lizhe Chen, Yujia Chen, Shihan Dou, et al. CompAct-Bench: A Benchmark for Working-Context Compaction in Long-Horizon Agent Tasks. arXiv:2611.25673, 19 November 2026. https://arxiv.org/abs/2611.25673

7. Jeanne Salle, Hardik Bhatnagar, Matthias Bethge, Sahar Abdelnabi, et al. Benchmarks Are Surprisingly Compaction-Friendly. arXiv:2610.31778, 22 October 2026, revised 20 November 2026. https://arxiv.org/abs/2610.31778

8. Tural Mehtiyev, Biruk Tadesse, Lawrence Arkoh, Wesley Assunção. When Instruction Files Go Stale: Documentation Debt and Hidden Cost in Coding Agents. arXiv:2611.09802, 6 November 2026. https://arxiv.org/abs/2611.09802

9. Thibaud Gloaguen, Niels Mündler-Sasahara, Mark Niklas Müller, Veselin Raychev, et al. Evaluating AGENTS.md: Are Repository-Level Context Files Helpful for Coding Agents? arXiv:2602.11988, 12 February 2026, revised 29 September 2026. https://arxiv.org/abs/2602.11988

10. Jai Lal Lulla, Seyedmoein Mohsenimofidi, Matthias Galster, Jie M. Zhang, et al. On the Impact of AGENTS.md Files on the Efficiency of AI Coding Agents. arXiv:2601.20404, 28 January 2026, revised 30 March 2026. https://arxiv.org/abs/2601.20404

11. Wei Wu. When Errors Become Narratives: A Longitudinal Taxonomy of Silent Failures in a Production LLM Agent Runtime. arXiv:2606.14589, 12 June 2026. https://arxiv.org/abs/2606.14589

12. Vaibhav Jain. Beyond Benchmarks: Can Small Open-Weight Models Get Real Coding Work Done? arXiv:2610.34241, 25 October 2026. https://arxiv.org/abs/2610.34241

13. Zixi Zhang, Jiayi Nie, Haoran Wu, et al. LARK: Lean-Assisted Reasoning for LLM-Generated GPU Kernels. arXiv:2611.02028, 1 November 2026. https://arxiv.org/abs/2611.02028

14. Archibald Browne, Eugene Lee, Cristopher Salvi. Proving LLM-Generated GPU Kernels Correct and Safe: Floating-Point Verification in Lean and VerCors. arXiv:2610.24548, 17 October 2026. https://arxiv.org/abs/2610.24548
