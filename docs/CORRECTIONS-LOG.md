# CORRECTIONS-LOG — every methodological challenge, what it changed, and what did not survive it

**Purpose.** The review of 2026-11-28 asked that the record of disagreements be preserved, because the cycle of proposal → criticism → revision is itself process evidence. It is not a substitute for controlled results. It is a record that claims were made and then bounded.

**Rule.** Nothing is deleted from the documents when it is corrected; the correction is recorded here with the evidence that forced it. Where a claim was in the **frozen archive**, it stays there unedited and the erratum lives here — an immutable record that gets quietly fixed is not immutable.

---

| # | claim as first made | who challenged | what the evidence showed | what changed |
|---|---|---|---|---|
| 1 | "The primary session was local-first." | agent self-check, 2026-11-28 | The main 6-day session ran 726 of 729 turns on remote `deepseek-flash`. | Claim scoped to subagent workload (71.9 % of all turns local); the headline was wrong and was withdrawn. |
| 2 | "Silent failures have no cost." | review 2, 2026-11-28 | They have cost — invalidated results, wasted compute, wrong published numbers — that is **not locally observable**. | `EMERGENT-VS-EXPLICIT.md` §4 rewritten: cost vs observability of cost. |
| 3 | "Local-first autonomous engineering." | review 2 | Assignment text was produced by a remotely hosted orchestrator. | Term adopted: **externally tasked, locally executed autonomous engineering**, with a 9-row provenance table. Prospectus §4. |
| 4 | "Three mechanisms (explicit, emergent, instrumented)." | review 3 | A fourth exists and matters in formal work: independent verification can dispute an **apparently successful** result, including the specification itself. | `EMERGENT-VS-EXPLICIT.md` now four mechanisms (E1–E4), with `chunk1_assume_bound_refuted` as the E4 instance. |
| 5 | Mechanism table implied classes of discoverable defect are disjoint. | review 3 | E2 *did* catch a silent failure (`challenge.py`), by reading the code. | Mutual-exclusivity claim withdrawn; the mechanisms overlap in what they find and differ in what makes them fire. E3's value restated as independence from agent attention, not exclusive reach. |
| 6 | "a `PATH` fact lost three times across 31 compactions." | review 3 | Transcript: established 15:06:31, in use 15:06:38/15:06:42, compaction 13 at 15:17:01.915, failures 15:17:56 **and** 15:18:00 (4 s apart), re-derived 15:18:09. **One boundary, two calls, 68 s.** | `DESIGN-THREATS.md` §5 and `COMPACTION-EXPERIMENT.md` §1 restated with timestamps. See erratum E-1 below. |
| 7 | "36 traps never lost." | review 3 | Unmeasurable: `AGENTS.md` was read 202 times, so traps were re-read, and a re-read fact cannot be observed to be lost. | Withdrawn. Replaced with: no evidence of trap loss, and no measurement either. |
| 8 | "A CI spanning zero refutes the hypothesis." (throughout `EXPERIMENTAL-DESIGN.md`) | review 3 | Statistically wrong, and at these n it converts a true medium effect into a false negative. | New §0b: five-row decision table, δ stated per experiment, TOST for equivalence, every "refuted if CI spans 0" deleted. |
| 9 | Implied power of the n = 12 designs. | review 3 (implied) | Exact sign test at n = 12, α = .05: 10/12 needed, **56 % power** at a true concordance of 0.80; 80 % power needs 0.869. n = 20 (15/20) gives 80 % at 0.80. | n = 20 becomes the default; n = 12 retained only with its power stated. |
| 10 | Probe-level independence (6 probes × 12 runs = 72 observations). | review 3 | Pseudo-replication; inflates power ~√6. | Analysis unit is the session-pair; cluster bootstrap over runs; mixed model if probe-level. |
| 11 | `steps-to-green` as an integer. | review 3 | A task that never goes green has no integer; silently dropping it biases toward the fast-failing arm. | Censoring rule: scored at the cap with `censored: true`, ceiling reported per arm. |
| 12 | Experiment E: per-model run against **B's** arm-2 median. | review 3 | Cannot separate model capability from environment effect. | 2×2 per model (model × environment), both environments on every model; pre-registered statistic is the interaction, not the per-model gain. |
| 13 | Verification = the script's exit code. | review 3 | The archive has the counter-example: `challenge.py` exited 0 having done nothing. | Rule added: a green result must name the property it checked. |
| 14 | Verification scripts are part of the tree the agent can edit. | review 3 | `Challenge.lean` is not hash-pinned; a weakened theorem plus a matching challenge passes. | Rule added: hash-pinned, read-only to the evaluated agent, pair voided on mismatch. |
| 15 | Single-arm compaction hypothesis (message vs file). | review 3 | Four arms are separable and the structured/anchored arms are the ones that would produce an artifact. | `COMPACTION-EXPERIMENT.md`: arms A/B/C/D, six-fact battery, four-outcome DV (remembers/retrieves/rediscovers/substitutes). |
| 16 | Arm D needs a blackhole feature (assumed). | self-check against the installed plugin | Checked 0.5.17 source and config surface: no verbatim-pin knob, but `om.observations.recorded` entries carry `relevance: critical` and survive compaction by construction. | Arm D redefined as seedable-today, with a 3-boundary dry run as the gate; true verbatim pin demoted to a conditional feature proposal. |

---

## Errata against the frozen archive

**E-1. `LOCAL-QWEN-SESSION.md` §6 row 6 and the "lost across compaction 13" bullet.** The archive states the toolchain path was "fixed at 15:26:32Z". The transcript shows the absolute path was in use at 15:06:31, 15:06:38 and 15:06:42 — 15:26:32 is when the `~/.elan/...` form became the standing habit, not when the problem was solved. The archive's own implication, that a fix made *after* the boundary was lost *across* it, is therefore backwards: the fix preceded the boundary by 11 minutes and was demonstrably in use 19 seconds before it.

The archive is frozen and is **not** edited. This entry is the erratum. Anyone citing `LOCAL-QWEN-SESSION.md` §6 should cite this instead:

> The absolute toolchain path was established at 15:06:31Z and used at 15:06:38Z and 15:06:42Z. Compaction 13 fired at 15:17:01Z. Bare `lake` returned at 15:17:56Z and 15:18:00Z; the path was re-derived at 15:18:09Z by a `which lake` probe. One boundary crossing, two failed tool calls, 68 seconds of recovery.

**E-2. `EXPERIMENTAL-DESIGN.md` field 14 of experiments B, C, D and the "What would refute the thesis" section** treated a zero-spanning interval as refutation. The archive copy is unchanged; the live document carries the corrected §0b. If the archive is ever reopened, this is the diff to apply.

---

## Entries 21-25, added 2026-12-05 after the research-gate review

| # | what was published | what the evidence showed | what changed |
|---|---|---|---|
| 21 | Cost components `$0.3555 + $0.8844 + $0.9945 = $2.2344` and `$0.4237 + $0.6059 + $0.6864 = $1.7160`, total `$3.9504`. | `data/tokens_by_model.json` holds 737,717 flash output tokens and 153,169 pro output tokens. At the published prices the components are 0.885260 and 0.606549, not 0.8844 and 0.6059; the total is 3.951143. The old values correspond to a different aggregation (about 737,000 flash output tokens), which §11.1 did not name. | The manuscript, claims and measurements now use six-decimal components that sum exactly; the reported total remains $3.95. |
| 22 | "Sixty-nine items were collected; agents classified 35 themselves (16 missing tooling, 8 misleading default, 6 unclear direction, 5 prompt defect), and 34 arrived as prose." | The in-tree 69-item registry holds 23 unclear directions, 9 surprising defaults, 9 missing tooling and 28 other. No partition yields 16/8/6/5. The registry's classified count is 41 and its prose count is 28. | §4.1 now reports the registry counts. The unsupported prompt-defect bucket is removed. The printed "sixteen traceable" count is registered as `fr.traceable`. |
| 23 | "Seventeen hours into the project, the floor file gained a section requiring ... a friction section." | `data/friction-items.json` records the instruction commit at 2026-11-25T20:10:17Z; the project start epoch gives 44.0 h. The 17 h reading came from the older, local-offset timestamp. | §4.1 now says "Forty-four hours". |
| 24 | README: "16 references, each verified against the arXiv API." Gate binding: `readme.refs_claimed` derived from `raw.bib_items`. | The README line describes the 16 works in `docs/LITERATURE-REVIEW.md`; Appendix C has 14. Both counts are true of different populations. The gate had compared the README count with the paper bibliography. | The binding now has a review note naming both populations; README and Appendix C are unchanged. This was a registry error, not a manuscript correction. |
| 25 | `release.json` named revisions 1-4 in `supersedes` but recorded no tag, revision or archived file for them. | The revisions exist outside this repository: revision 1 in the frozen package's `manuscript/archive-revision-1`, revisions 2-4 in the casestudy tree and the frozen package. A correction that deletes what it corrects is not a correction. | The three files for each revision (Markdown, LaTeX, PDF) are archived under `release/v1`-`release/v4` and listed in the release manifest, so the `supersedes` entries now resolve. |

**Typesetting.** The corrected manuscript was rebuilt with lualatex. The PDF is 24 pages under the current font metrics; the previous PDF was 23. `README.md` and the `paper.pdf_pages` measurement are updated from 23 to 24. No prose changed in that rebuild beyond the corrections above.

## What the log is for

Two observations from keeping it:

1. **Every challenge that landed was about a claim being *stronger than its evidence***, never about the evidence being absent. The dataset held through four rounds of review; the phrasing did not. That is the failure mode to expect from an agent-written corpus, and it argues for a reviewer whose job is to weaken sentences rather than to check numbers.
2. **The two errors found in the agents' own documents were self-announced** (the "47 traps → 36", the "29 → 25 unaudited lemmas") and the two found by review were not. A corpus that reports its own corrections is not thereby safe from confident overstatement — it is safe from *silent* overstatement.

**Not claimed:** that this log makes the research reproducible, or that process evidence substitutes for a controlled result. It is a record of what was retracted and on what evidence.

---

## Entries 17-20, added 2026-11-28 after external review of the released package

| # | claim as made | who challenged | what the evidence showed | what changed |
|---|---|---|---|---|
| 17 | "the three-axiom allowlist ... so a proof cannot introduce `Classical.choice`" | external review, reading `WaveTheorem/Checks/AxiomAudit.lean` | The allowlist is `[propext, Classical.choice, Quot.sound]`. `Classical.choice` is permitted; what the audit actually rejects is a per-theorem `native_decide` axiom and any unlisted name. | `REPORT-001-v2` §2.2 states the allowlist and the rejection rule exactly, and reports footprints per theorem (the value theorem uses two, several campaign declarations none). |
| 18 | friction "0 of 43 before, 34 of 75 after"; `instruction_ts='2026-11-25T20:10:17-05:00'` | external review, interpreting the recorded offset literally | Two defects, one in the metadata and one in the population. The commit instant is 20:10:17**Z**; the recorded string labelled it -05:00, which read literally moves the boundary five hours later and misclassifies nine dispatches (57/9 before, 61/25 after). Separately, the event set contained one dispatch from another project and one from the evidence-collection window, so the engineering population is 116 dispatches. | `enrich_friction.py` now records the timestamp in UTC with the local reading as a second field, excludes non-project and collection dispatches, and emits both populations. Corrected headline: **0 of 43 before, 33 of 73 after**, over 116 engineering dispatches. |
| 19 | "a frozen archive of 631 files accompanies this paper" | external review of the distributed package | True of the frozen record, false of what ships. The sanitized package is 96 files; neither directory carried a file-level manifest. | The report distinguishes both artifacts by name and size; the package now carries `SHA256SUMS` over every file, `ARCHIVE-MAP.md` mapping each file to its archive source, the pinned patch and base commit, and a reproduction note. Package is now 105 files. |
| 20 | "a natural experiment" | external review | The instruction was never withheld from a comparison set; no arm was randomised; dispatches differ in task, model and length. | Terminology changed throughout to "uncontrolled observational before-and-after comparison", and §10 lists the absence of a control arm as a threat to validity. |

Two of these (17, 18) are errors of fact in the released revision, and both were found by a reader with the evidence in hand rather than by us. That is now twice in this project's short history, and it is the argument for shipping the evidence with the claim.

## Entry 21, added 2026-11-28 after measuring the early-engagement impression

| # | claim as made | what the evidence showed | what changed |
|---|---|---|---|
| 21 | "agents in the mature environment begin substantive proof work around turn 4, against 15-30 early in the project" (operator's impression, offered as a 73-87 % reduction) | 70 engineering sessions measured with mechanical call classification (`METRICS.md`, `task-engagement.json`). Time to first task-specific read fell from 21 calls to 1-2, but because handoff prompts began naming the design document. Time to **first implementation** did not fall (medians by day 34, 38, 10, 25, 44.5; range 6-99). Startup friction was 0.0 in the median session, never above 0.2: the opening was spent reading, not failing. The one robust correlation (first-edit latency vs session length, rho = +0.55) runs opposite to the hypothesis and is most likely task scale. | The claim is reported as a hypothesis with its measurement, not as a finding (`REPORT-001-v3` §5.7). The surviving, testable form is narrower: an environment helps retention by making constraints prominent in the handoff, not by shortening the path to work. |

This is the fourth claim in the project corrected by measurement rather than by argument, and the first where the measurement contradicted an observation made by the operator rather than by an agent. The impression was not foolish: discovery prefixes really did fall by a factor of ten. The error was attributing the fall to the agent's engagement rather than to the document that told the agent where to start.

## Entry 22, added 2026-11-28 after an external review of the source-access finding

| # | claim as made | what the review showed | what changed |
|---|---|---|---|
| 22 | the session "never read the kernel source", and (earlier) that omitting vendor material from the package resolved the licensing question | The measurement was sound; both inferences drawn from it were not. A transcript audit establishes absence in the *named-call record*, not absence from context, and it says nothing about what a generated representation may carry. Nor does standalone proof rechecking imply end-to-end pipeline reproducibility. | `REPORT-001-v5` §10.4.1 states the finding with its coverage limits and explicitly declines the causal reading; §10.5 splits reproducibility into five levels and says which two this report establishes; §10.7 keeps vendor material, derived representations and independently authored proofs distinct and adjudicates no licence. §12 gains the audit's limits as a threat. |

This is the fifth correction in the project forced by a reader rather than by us, and the pattern is consistent: the measurement survives, the sentence built on top of it does not.
