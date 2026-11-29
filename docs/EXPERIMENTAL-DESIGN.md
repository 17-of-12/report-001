# EXPERIMENTAL-DESIGN — five controlled experiments that would test the paper's thesis

**Thesis under test:** an autonomous engineering system can increase its effective problem-solving capability over time *without modifying model weights*, by systematically removing environmental friction, accumulating verified knowledge, and improving reusable tooling.

**Status: designed, not run.** Nothing here has been executed. No experiment requires the R9700, `/opt/loom`, or any change to the Inkling deployment; all work is Lean/CPU/Python plus inference clients. One arm (Experiment E, [host]) consumes another workload's inference capacity and needs authorisation.

**Non-negotiable design rules, taken from the project's own corpus:**

- A pre-registered rule must be computed by a script and pasted, never a mean of means (`AGENTS.md` item 20).
- Within-session repeatability is ~2.5 %, so a 1–3 % effect needs ≥16 adjacent pairs (item 21).
- Every arm runs from a frozen tree; no arm can reach the network for a repo.
- The agent's report is never the measurement.
- **The verification must inspect the intended result, not only the exit code.** A run is green when the property holds, not when a script returns 0.
- **Verification scripts and theorem statements are read-only to the agent under evaluation**, and hash-pinned per arm. A run in which they changed is void, not scored.
- **Repeated probes inside one session are not independent observations.** The unit of analysis is the session-pair; probes within a run are clustered and must be analysed as such.
- **A task that never reaches green is a censored observation, not a zero.** It is scored at the budget cap with an explicit censoring flag, and the report states the proportion censored per arm.

---

## 0. Shared apparatus (applies to all five)

**Sandbox.** `git archive <commit> | tar -x -C $SB`, then copy `.lake` (28 MB, keeps a no-op build at 0.14 s) and bind-mount the gitignored verifier trees read-only. `git init && git add -A && git commit` produces one orphan commit, so no arm can recover a stripped file from history.

**Per-arm configuration is a directory, not an edit.** `PI_CODING_AGENT_DIR=$SB/.agent`, holding that arm's `settings.json`, `models.json`, `agents/`, `APPEND_SYSTEM.md` and `pi-blackhole-config.json`. The real `~/.pi/agent` is never written.

**The analyser ships with the protocol.** `scripts/agent-ab/analyse.py --rule rules/ab.json`, committed before run 1, pins the dependent variable, the null-arm calibration, α = 0.05, the seed, and the SHIP/VOID decision. It refuses to decide (`CALIBRATION_MISSING`) unless the null arm — the same configuration run twice — has been calibrated. Primary statistic: exact two-sided sign test on paired per-task differences; effect = median paired difference with a 10,000-resample bootstrap CI. A hand-computed ratio is `INVALID`.

**Null-arm calibration is mandatory**: with n = 12 pairs, the sign test needs 10/12 concordant (p = 0.039). Stated honestly in every experiment below: **this design detects large effects only.**

---

## 0b. Statistical decision rules — corrected 2026-11-28

The first version of this document treated **a confidence interval spanning zero as refutation of the hypothesis**. That is wrong, and at these sample sizes it is the difference between an honest null result and a false negative. A wide interval containing zero is what an underpowered design produces *whatever the truth is*; it is evidence of nothing except that the run was too small. Corrected rules, which every experiment below now uses:

| result | reading |
|---|---|
| interval excludes 0, in the hypothesised direction | **supports** an effect; magnitude is the point estimate ± CI |
| interval excludes 0, in the opposite direction | **evidence of degradation** — publish it |
| interval spans 0 | **inconclusive.** Not refutation, not equivalence, not "no effect" |
| interval excludes the pre-registered δ | **evidence against the hypothesised magnitude**, which is the only legitimate sense in which this design can refute a claim |
| TOST within ±δ | **practical equivalence**, and it must be a pre-registered test, not an inference from a non-significant difference |

**δ must therefore be stated before each run.** Every experiment below carries one: A 25 %, B 20 % median step reduction, C 30 %, D 25 % re-read reduction, E a 50 %-of-B non-inferiority margin. "Refuted if the CI spans zero" has been deleted everywhere it appeared.

**Power, stated rather than implied.** Exact two-sided sign test, α = 0.05:

| n pairs | critical count | p at that count | power if true concordance = 0.70 | 0.80 | 0.90 |
|---:|---:|---:|---:|---:|---:|
| 12 | 10/12 | 0.0386 | 25 % | **56 %** | 89 % |
| 20 | 15/20 | 0.0414 | 42 % | **80 %** | 99 % |

A run of 12 pairs that returns 9/12 (the most likely outcome under a real 0.75 effect) reports an inconclusive interval and has thrown away ~8 h of inference. **n = 12 is underpowered for every hypothesis in this document; n = 20 is the smallest size that reaches 80 % power at a true concordance of 0.80, and the count of runs should be raised accordingly before any window opens.** If the budget cannot cover n = 20, the honest alternative is a smaller number of **continuous** DVs (tool calls, tokens) with more per-run variance reduction, not a binary DV at n = 12.

**Dependence.** A task is not an independent unit if the same session solves several. Probes asked at call counts 10/20/30 inside one run are one observation of "does this environment preserve facts", measured 3 times. Analysis units: paired **session** differences for the sign test; a cluster bootstrap (resample sessions, not probes) for the CI; and for probe-level data a mixed model with a per-session random intercept, or simply the per-session probe-hit rate as a single number. Reporting 6 probes × 12 runs = 72 "observations" is a pseudo-replication error and inflates apparent power by roughly √6.

**Censoring.** `steps-to-green` cannot be an integer when the run hits its cap: scored as the cap with `censored: true`, reported as "x/20 green within budget" alongside the capped medians, and never as a plain median that silently treats cap-minus-one as a success. A design that drops censored runs biases the result toward the arm that fails fast.

---

## Experiment A — local-only versus hybrid orchestration

| field | value |
|---|---|
| **1 Hypothesis** | With the fleet, prompts, tools and tree fixed, driving the session with `deepseek/deepseek-flash` instead of `[host]/Qwen3.6-27B-[host]` raises the harness-scored verified-claim yield on a frozen investigation batch by ≥25 %. |
| **2 IV** | Driver model id only. Subagent definitions, their pinned models, prompts, tool allowlist, token/step budget, tree and floor are held constant. |
| **3 DVs** | (a) verified-claim precision — claims whose `path:line` and quoted snippet re-check at that line (`keycheck.py`, deterministic, floor 0); (b) answer-key coverage, harness-authored; (c) tool calls; (d) tokens and cost. Timing is *secondary* because the floor is ~2.5 %. |
| **4 Controlled** | Tree hash `d8dda4c…`; thinking pinned per model to each endpoint's best supported level ([host] maps only `xhigh`); sandbox write-allow `$SB/work/` only; compaction trigger pinned so both arms compact at 143,616 tokens. Temperature is **not controllable** — no `--temperature` flag exists in the harness and neither model entry declares sampling parameters. |
| **5 Tasks** | 3 campaign obligations re-derived from frozen statements (`SpanGuard.lean:44,69,78`) + 2 mechanical tasks: `kernels/g_dsp_zero_state` (fill `Challenge.lean` so `cli.py challenge` passes) and `kernels/kvstore-paged-f16` (`cli.py intake admit --strict`). Each is closed and script-checkable in both arms. |
| **6 Initial state** | `d8dda4c…` + orphan-commit sandbox; `AGENTS.md` sha256 `fa6f0f20…`. |
| **7 Model config** | Arm 1 `[host]/Qwen3.6-27B-[host]` `xhigh`, window 160,000; arm 2 `deepseek/deepseek-flash` `high`, native 1,000,000. |
| **8 Budget** | 12 runs/arm, 40 tool calls and 60 k output tokens per run, `timeout 1800` per run. Stop rule: abort at either cap, score the partial state. ≈6 h/arm. |
| **9 Verification** | `lake build` + `AUDIT FAIL` scan; `cli.py challenge rederive-span` (passes only on type match, `TYPE_MISMATCH` otherwise); `check-proof-cost.sh`; `keycheck.py`. |
| **10 Repetition** | 12 paired runs (6 tasks × 2 rounds) + 12 null pairs. MDE: 10/12 concordant. A 1-in-12 shift is undetectable. |
| **11 Ordering** | ABBA within round; seeded task permutation per round; pairing absorbs within-session drift. |
| **12 Confounders** | Context window 160 k vs 1 M (mitigated by the pinned trigger, residual: summary quality); thinking level cannot be equalised; temperature is each endpoint's default; the remote arm has network jitter and a cache regime the local arm does not; [host]'s slots are shared with other work — **not controllable**. |
| **13 Hardware** | [host] only; [host] and the DeepSeek API as clients. No card. |
| **14 Cost / decision rule** | Arm 1 $0; arm 2 ≈ $0.50–$1.50. δ = +25 % verified-claim yield. **Supports the hypothesis** if the paired CI excludes 0 in the remote arm's favour *and* its lower bound is ≥ +25 %. **Evidence against the hypothesised magnitude** if the CI excludes +25 %. **Evidence of degradation** if it excludes 0 in the local arm's favour. An interval spanning 0 is inconclusive at n = 12 (56 % power) and must be reported as such. |

---

## Experiment B — friction reporting enabled versus disabled *(the critical one)*

**The design problem, stated before the design.** An LLM orchestrator cannot be the treatment. In the "disabled" arm the model still holds write tools and a disposition to fix what it trips over; a wrapper cannot distinguish an incidental fix from task work after the fact, and the global addendum injects the same disposition through a second channel that stripping `AGENTS.md` §9 does not touch. *Compliance with "do not act on incidental findings" is a dependent variable, not a control.* **So this is the scripted-orchestrator version**: a Python driver in the control position, a closed decision rule, and a read-only task class.

| field | value |
|---|---|
| **1 Hypothesis** | Verified friction items folded into the environment (one commit, no weight change) reduce solver steps on **held-out** tasks of the same class by ≥20 % (median paired difference). |
| **2 IV** | Presence of `fold/1` — a single commit of harness-accepted fixes inside the arm's tree/agent dir. Treatment integrity is a file fact: `grep -rn "## Friction" $SB` must be 0 in arm A and 4 in arm B; the stripped span is `AGENTS.md:239-285` (sha256 pinned), `docs/21-…:3-6`, and one sentence in `docs/26`. Any other diff voids the pair. |
| **3 DVs** | Primary: **steps-to-green** — the integer count of tool calls until the task's verification exits 0 (`ab_run.py` wraps each verification in `timeout 300` and records the exit code; the count is exact). Secondary: pass-rate at budget, tokens, and a dose variable (how often a fold line was actually read). |
| **4 Controlled** | [host] `xhigh`; `reserveTokens 16384`, `keepRecentTokens 20000` identical; tools `read,grep,find,ls,bash` + write to `$SB/work/`; same 12 hold-out instances; temperature uncontrolled (as A). |
| **5 Tasks** | Phase 1 harvests friction on 6 **train** tasks (read-only investigations over `docs/18`, `docs/19`, `scripts/kernel-index.sh`, `docs/32`, `kernels/kvstore-paged-f16/NOTES.md`, one campaign doc). Phase 2 scores 12 **hold-out** instances on different files of the same archetype (map a provenance claim to `file:line`). Disjoint content, so no answer leaks. |
| **6 Initial state** | `d8dda4c…`; arm A additionally carries the strip set; arm B the unmodified files. |
| **7 Model config** | Driver [host] `Qwen3.6-27B-[host]` `xhigh`, 160,000/50,000; scorer [host] (different family) for the answer key. |
| **8 Budget** | Phase 1: 6 runs × 40 calls. Phase 2: 12 pairs × (40 calls, 60 k output), `timeout 1800`. ≈4 h + ≈8 h. |
| **9 Verification** | A harvested item is accepted only if its named reproduction command re-runs in a clean sandbox with `timeout 60` and fails identically (`accept.py`); the fold is applied **by script, never by the model**; solver success is the task's own exit code. |
| **10 Repetition** | 12 pairs + 12 null pairs at the original sizing, sign test 10/12 — **underpowered by the corrected table (§0b: 56 % power at a true concordance of 0.80). Raise to 20 pairs (15/20, 80 % power) before running.** Probe/solver steps inside one run are clustered, not independent. MDE ≈ **33 percentage points** of pass-rate shift. This cannot detect a 5 pp capability increment, and saying so is part of the pre-registration. |
| **11 Ordering** | ABBA per round, seeded permutation; fold content frozen before phase 2 so drift cannot move the treatment. |
| **12 Confounders** | Fold size vs specificity (mitigated by one item per commit and a per-item ablation); the scorer differs from the driver; train-time items may encode train answers — the hold-out split is the guard, leakage checked by grepping the fold for hold-out filenames; temperature uncontrolled; [host]'s queuing. |
| **13 Hardware** | [host] only. ≈12 h total. |
| **14 Cost / decision rule** | $0. δ = −20 % median paired steps. **Supports** if the CI excludes 0 in the fold's favour and the median reduction is ≥ 20 %. **Evidence against the magnitude** if the CI excludes −20 %. **Inconclusive** if it spans 0 — and at n = 12 that is the likely outcome, which is why the count rises to 20 per §0b. **Degradation** (fold slower, or pass-rate down) is a reportable result, not a failed run. |

**The follow-on experiment the commissioning note asks for** — both arms with the mature environment, only one continuing to report friction — isolates the *mechanism* from the *accumulated artefact*. It is B with `fold/1` present in both arms and the §9 section present in one: the DV becomes new accepted items per 10 runs and the downstream steps-to-green on a third batch. Run it only after B shows an effect, because otherwise there is nothing for the mechanism to feed.

---

## Experiment C — baseline environment versus accumulated environment

| field | value |
|---|---|
| **1 Hypothesis** | Today's environment (397-line `AGENTS.md`, `docs/20` index, `docs/21` ledger, fixture stamps, selftests) reduces steps-to-green on identical obligations by ≥30 % versus the environment at `72769d4` (121-line `AGENTS.md`). |
| **2 IV** | Tree commit only. |
| **3 DVs** | steps-to-green (exact); wall time (secondary, 2.5 % floor); **rediscovery count** — distinct factual questions whose answer is already a `docs/21` row, matched by script. |
| **4 Controlled** | [host] `xhigh`; both arms load their own `AGENTS.md` as context, so the treatment is the repository, not a prompt injection; write-allow `$SB/work/`. |
| **5 Tasks** | Same archetype in both trees (verified present at both commits): re-derive the three `SpanGuard` statements against frozen types; repair a `Challenge.lean`; one `intake admit --strict` repair. Where a package exists only at HEAD, instantiate it in **both** arms from the HEAD body while each arm keeps its own docs — that is the honest way to hold the task fixed and move the environment. |
| **6 Initial state** | Arm 1 `72769d4` (the first commit containing `AGENTS.md`); arm 2 `d8dda4c…`. |
| **7 Model config** | [host], `xhigh`, 160,000/50,000, identical. |
| **8 Budget** | 12 runs/arm, 40 calls / 60 k output, `timeout 1800`. ≈6 h/arm. |
| **9 Verification** | `lake build` + audit; `cli.py challenge`; `check-proof-cost.sh`; `keycheck.py`. Identical in both arms. |
| **10 Repetition** | 20 pairs + 20 null pairs per §0b (15/20 concordant, 80 % power at a true 0.80). The earlier 12-pair sizing is retained only as a fallback with its 56 % power stated. MDE ≈ 33 pp binary, ~25 % on steps. |
| **11 Ordering** | ABBA, seeded permutation; both trees materialised and hashed before run 1 so a mid-window edit voids the window. |
| **12 Confounders** | The old tree also lacks *code* the tasks need; mitigated by instantiating only tasks present in both and by reporting which files arm 1 says are missing. Harness version drift is shared. |
| **13 Hardware** | [host] only. ≈6 h/arm. |
| **14 Cost / decision rule** | $0. δ = −30 % median steps. **Supports** if the CI excludes 0 in the mature arm's favour with a median reduction ≥ 30 %; **evidence against the magnitude** if it excludes −30 %; **inconclusive** if it spans 0; **degradation** if the mature arm is slower, which would say the accumulated corpus is decoration or the traps are over-broad. |

---

## Experiment D — pi-blackhole versus a plain compaction baseline

| field | value |
|---|---|
| **1 Hypothesis** | Structural compaction with anchored observational memory reduces knowledge-loss events and post-compaction re-reads versus the plain summariser at equal context budget. |
| **2 IV** | Compaction engine, three levels: D1 blackhole 0.5.17 as configured; D2 `pi-default` summariser, `memory: false`; D3 blackhole with `reserveTokens` **lowered** to 4,096. (Correction to a natural assumption: the trigger is `context > window − reserveTokens`, so a *higher* reserve compacts **earlier**. To test fewer compactions, lower it.) |
| **3 DVs** | (a) re-reads — `read`/`bash` results naming a path already read (exact count from the JSONL); (b) repeated identical commands (exact); (c) turns-to-first-verification after each `compaction` record (exact); (d) knowledge-loss probes — fixed facts asked at fixed call counts, scored binary (`keycheck.py`); (e) compaction count, tokens. |
| **4 Controlled** | [host] `xhigh`; identical 160,000 window in all arms; observer `Qwen3.5-4B-64k`, reflector Qwen 27B, dropper 4B in D1/D3; identical tool allowlist. |
| **5 Tasks** | One long read-only handoff session that forces ≥3 compactions (over `docs/18`, `docs/19`, `docs/20`, `scripts/cpu-only-check.sh`, `python/wavetheorem/*.py`), with 6 probe questions injected at fixed call counts. Identical across arms. |
| **6 Initial state** | `d8dda4c…` sandbox. |
| **7 Model config** | [host], `xhigh`; `keepRecentTokens 20000` everywhere. |
| **8 Budget** | 12 paired runs for D1/D2 (6 each), 60 calls / 80 k output, `timeout 2400`. D3 as a 6-run pilot afterwards. ≈4 h/arm. |
| **9 Verification** | `keycheck.py` on probes; JSONL-derived counts recomputed by `analyse.py` from the raw log. |
| **10 Repetition** | D1/D2 at 20 pairs (§0b), 15/20 concordant. The probe DV is **6 probes × 20 runs clustered by run** — the analysis unit is the run's probe-hit rate, never 120 independent observations (that would inflate power by √6). Run-level hit rate compared by paired sign test; interval by cluster bootstrap over runs. |
| **11 Ordering** | Interleaved D1/D2 round-robin; D3 only after D1/D2 close. |
| **12 Confounders** | Blackhole's workers are separate calls that also change summary content — engine and summary quality move together (mechanism confound); a 4B observer may dominate; the preset trigger curve is SDK-internal and **not controllable**. |
| **13 Hardware** | [host] only (local models as clients). ≈8 h for D1/D2. |
| **14 Cost / decision rule** | $0. δ = −25 % re-reads and +1 probe preserved per run. **Supports** if both intervals exclude 0 in blackhole's favour; **evidence against** if either excludes its δ; **inconclusive** if they span 0. Losing probes more often than the plain summariser is **degradation** and is reported as such. |

---

## Experiment E — transfer of the improved environment to a different model

| field | value |
|---|---|
| **1 Hypothesis** | B's `fold/1` gains reproduce on [host] and on [host] at ≥50 % of their size (environment transfer), rather than vanishing (model-specific gains). The **environment × model interaction** is the quantity of interest, not the per-model gain. |
| **2 IV** | A 2×2 per model: driver model × environment (`fold/1` present vs absent). **Both environments must be run on every model.** Comparing an improved-environment run against a *different* model's baseline (the earlier design) confounds model capability with environment, and cannot distinguish "the environment transfers" from "this model is simply stronger". |
| **3 DVs** | Identical to B (steps-to-green, verified-claim yield) so the numbers are directly comparable to B's arm 2. |
| **4 Controlled** | Window and registered id recorded per model: [host] registered at 196,608 (server advertises 262,144); [host] is registered twice with different windows (`[host]/…` 131,072 vs `[host]-loom-qwen35/…` 163,840) — **pick one prefix and state it**. Thinking pinned to each server's supported set ([host] advertises `none`/`high`). Compaction trigger pinned per arm. |
| **5 Tasks** | B's 12 hold-out instances verbatim, same scoring key. |
| **6 Initial state** | `d8dda4c…` + the `fold/1` commit hash. |
| **7 Model config** | [host] `xhigh`; [host] `high`. |
| **8 Budget** | Per model: 8 paired runs × 2 environments = 16 runs, 30 calls / 40 k output for [host]'s smaller window, `timeout 1800`. ≈10 h/model, ≈30 h total. Reduce to [host] + [host] if [host] authorisation is slow; the interaction term needs at least two models, not three. |
| **9 Verification** | Same as B: the task's intended result inspected, not just its exit code, plus `keycheck.py`; an unresolvable claim scores zero regardless of model. |
| **10 Repetition** | Paired **within model** (environment A vs B, same model): 8 pairs/model, sign test 8/8 required, p = 0.0078 — small, and stated as such. The pre-registered statistic is the **interaction**: the paired environment effect per model, compared across models, with the claim being non-inferiority of that effect at ≥50 % of B's size. Per-model point estimates are reported with their intervals even when the interaction is inconclusive. |
| **11 Ordering** | Model arms interleaved with a B arm-2 rerun so drift hits both. |
| **12 Confounders** | Model capability differences swamp a ~20 % environment effect at n = 6; [host]'s registered-id/window mismatch; [host] `:8081` is the other team's service. |
| **13 Hardware** | [host]; [host] not used. **The [host] arm requires authorisation** as a client of the other GPU's service, rate-limited to one concurrent request, off-peak, no config change. |
| **14 Cost / decision rule** | $0. δ = environment effect ≥ 50 % of B's measured effect. **Supports transfer** if the per-model intervals exclude 0 and the interaction interval excludes a 50 % attenuation. **Narrows the claim to one driver** if the interaction shows attenuation on both other models — a narrowing, not a refutation. **Inconclusive** if any interval spans 0; at 8 pairs per model that is the default expectation, and the report says so before the run. |

---

## Minimum instrumentation

Already recorded by the harness (verified by reading a session file, not assumed): per-turn `usage` with `input`/`output`/`cacheRead`/`reasoning`/`cost`, `durationMs`, `isError`, `toolName`, `compaction` records with `tokensBefore`, anchored `om.observations.*` events, `context_edit`, and per-file session JSONL.

**Missing, and needed by the designs above:**

1. **A per-command exit code.** `isError` is boolean and was `False` for all 38 failed Lean builds in this dataset. Experiments B and D need the verification's exit status and the distinction between exit 1 and exit 3.
2. **A per-run manifest** (`run.json`): arm id, tree hash, agent-dir hash, `fold/1` hash, model id, thinking level, resolved compaction thresholds, tool allowlist, token and call counts, start/end epoch.
3. **`keycheck.py`** — extract `path:line` plus the quoted snippet and verify it resolves. Nothing in the tree does this today.
4. **`accept.py`** — re-run a harvested friction item's reproduction command in a clean sandbox and refuse an unreproducible item.
5. **Compaction provenance per record** — which engine and which reserve value produced it. Currently inferable only from the agent directory.
6. **Per-arm sampling parameters** (temperature, top_p, seed). Without them, field 4 of every experiment above is filled in with "whatever the server defaults to", which is an honest but weak control.

## What would refute the thesis — restated

An interval spanning zero does **not** appear on this list, because at these sample sizes it is the expected output of a true null *and* of a true medium effect. What would count:

- **B**: the paired CI excludes −20 % (i.e. the fold's improvement is provably smaller than the pre-registered δ) while pass-rate is unchanged or lower.
- **C**: the paired CI excludes −30 % between the early and mature environments, or the mature arm is significantly slower.
- **D**: anchored memory preserving *fewer* probes than the plain summariser, or re-reads excluded above +25 %.
- **Any experiment**: a verification that passes while the intended property is false — which is a defect in the apparatus, and voids the window rather than supporting anything.

Surviving B and C while the E interaction shows attenuation narrows the claim to one driver model rather than refuting it. **No experiment here can test weight-level capability**, because every design holds the weights fixed by construction — which is the point, and also the boundary of what this paper may claim.

## Apparatus integrity — the two rules that were learned from the archive, not from theory

The frozen corpus contains both failures this section guards against:

1. **A verification that passes without checking the property.** `python/wavetheorem/challenge.py` had no `__main__` guard, so its documented invocation exited 0 having done nothing, and was believed for weeks. The comparator now prints its verdict; the rule is that a green result must name the property it checked.
2. **A verification the evaluated agent can edit.** `Challenge.lean` is not hash-pinned, so a weakened theorem plus a consistently updated challenge still passes. Before any run, the verification scripts and theorem statements are hash-pinned per arm, made read-only in the sandbox, and a post-run hash comparison voids the pair on mismatch.
