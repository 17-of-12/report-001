# Four mechanisms of environmental improvement — explicit, emergent, instrumented, verified

**Status:** framing note, not a result. Written after the completed local session contradicted the mechanism we designed. Not included in the frozen archive (`wavetheorem-research-evidence-20261128T2114Z`), which stays immutable.

**Revision:** E3 and E4 added, and the claim that the mechanisms partition the defect space withdrawn, after a second methodological review (2026-11-28). See `CORRECTIONS-LOG.md` entries 2, 5, 6.

---

## 1. The four mechanisms

**Explicit environmental feedback (E1).** The harness instructs every agent to end its report with a friction section: unclear directions, surprising defaults, missing tooling. An orchestrator adjudicates each item and, where valid, changes the environment — a trap in the floor file, a gate, a script — before the next dispatch. The improvement is *reported*, then *implemented*, then *inherited*.

**Emergent environmental improvement (E2).** An agent working a task notices that one of its own tools is broken, or that a documented command does nothing, and repairs it in passing. No reporting slot, no adjudication, no ledger. The improvement is *inherited* but was never *proposed*.

**Instrumented environmental improvement (E3).** (Added after the first review.) No agent reports and no agent notices: a wrapper, gate or monitor observes an anomalous outcome — a documented command that exits 0 with no output, a test that passes without asserting, a claim with no hash behind it — and files it. E3 does not depend on any agent choosing to look.

**Independent verification (E4).** (Added after the second review.) Nothing in the run reported, noticed or flagged anything — the run looked successful — and an **external correctness check** established that the result is wrong anyway. This is the mechanism that catches a weakened specification: a command can exit 0, emit output, produce a certificate, and still fail to establish the intended property, because the property itself was changed. The project's own gap is the example — `Challenge.lean` is not hash-pinned, so a weakened theorem with a consistently updated challenge passes the comparator.

**A correction to the first draft of this taxonomy.** It implied the mechanisms partition the defect space by class. They do not: E2 *did* catch a silent failure — the agent read `challenge.py` while using it and noticed the missing `__main__` guard. E3's value is not that agents cannot catch silent failures; it is that E3 does not *depend on an agent choosing to look*, and so applies to the whole task surface rather than to the parts an agent happens to read. The categories overlap in what they can find and differ in what makes them fire.

All four end with a better environment and unchanged weights. They differ in *where the judgement happens* and in *what makes them fire*: E1 externalises judgement to an orchestrator that can reject a bad request; E2 keeps it local to the agent that hit the problem, fast and unreviewed; E3 moves it into the tooling, which observes outcomes at a scale no agent can read; E4 moves it outside the run entirely, to a check that is allowed to disagree with the specification.

## 2. What the dataset shows

| mechanism | evidence | rate |
|---|---|---|
| E1, before the instruction existed | 0 friction sections in 43 dispatches | 0 % |
| E1, after | 34 sections in 75 dispatches; 69 items; 16 traceable to a change on disk | 45 % of dispatches |
| E1, in the 9 h 15 min dedicated session | assignment said "end with `## Friction`"; the final report has none | **0 %** |
| E2, in the same session | `challenge.py` had no `__main__`, so its documented invocation exited 0 having done nothing; repaired in passing | 1 occurrence |
| E4, project-wide | `chunk1_assume_bound_refuted` — the verifier proved the *deployed* `index.assume` value `2097216` false for C=256 (true bound `2097407`; the violation is a 191-wide band). Nothing in the deployment reported anything; an independent check disputed a bound the code had been running on | 1 occurrence, and it is the paper's strongest single result |
| E3, project-wide | mechanisms exist and fire by design (the deployment-ledger hash check runs inside the CPU gate and fails loudly on drift; the fixture `PROGRAM.sha256` gate refuses an out-of-bounds case) | **no recorded instance of E3 catching something nobody had already noticed** — the honest state, and a reason not to claim E3 as an observed mechanism |

The E1 zero is the interesting number. It is not non-compliance in the ordinary sense: the session never reached a report boundary that the instruction could catch, and the operator's own brief asked for the report "at the end". The mechanism assumes a *reporting boundary per dispatch*; a nine-hour single-assignment session has exactly one, at the very end, and by then the agent's context has been compacted 31 times and the friction paragraph has long since scrolled out of it.

The E2 occurrence happened in the last hour.

## 3. Why this changes the paper's claim

If we had written the paper before the session closed, we would have said: *agents report friction when instructed, and the orchestrator converts reports into environment changes.* That is true of E1 in the multi-dispatch regime and false in the long-horizon regime, and the paper would have generalised the wrong way.

What survives is weaker and more interesting: **the environment improves, and there are two routes to improvement; the instructive one is fragile in exactly the sessions where improvement matters most.**

That has a design consequence. If E1 fails when a session is long and E2 fires when the agent is deep in a task, then the harness should not rely on a report at the end of a long run. It should either (a) require a friction line at each verify/fail transition, not per dispatch, or (b) capture E2 in the tool layer — a wrapper that notices a documented command exiting 0 with no output and files it automatically.

## 4. What the distinction predicts

Testable, and each prediction is cheap:

1. **E1 rate falls with session length.** In the existing corpus, dispatches longer than 400 turns should report friction less often than short ones. The dataset can test this today: 118 dispatches with `task_len`, `result_len`, turn counts and a `has_friction` flag.
2. **E2 rate rises with iteration depth.** More tool calls per task → more chances to notice a broken tool. Measurable as "incidental fixes per 1,000 tool calls" if we classify report paragraphs that way.
3. **The mechanisms surface different *classes* of defect — but not disjoint ones.** E1 surfaced obstacles (a missing helper, a misleading default). E2 surfaced a *silent* failure (`challenge.py`), and it did so by **reading the tool while using it**, not by experiencing friction: the agent recorded success and moved on, then noticed the guard was missing for an unrelated reason. A friction report could not have carried that finding, because the agent had nothing to report. E4 surfaced a **false specification** (`chunk1_assume_bound_refuted`), which no run-level mechanism can reach: the code was doing exactly what it was told.
4. **E2 findings are under-reported by construction.** An agent that fixes a tool in passing has no incentive to describe it, and the orchestrator never sees it. Our 1-in-1 record is a floor, not a rate.

Prediction 3 is the one worth designing around, and the first draft of this note stated it wrongly. Silent failures **do** have cost — they invalidate results, waste subsequent computation, and can carry a wrong conclusion into a published number. What they lack is not cost but **local observability of cost**: the agent that runs a command which exits 0 having done nothing experiences success, records success, and moves on. Friction reporting is a channel for *perceived* cost, so a failure whose cost lands three steps later, on someone else's turn, or in a result nobody re-checks is structurally unlikely to be reported — not because the cost is zero, but because the agent never sees the invoice.

That distinction determines which mechanism can find which class of defect:

| defect class | perceived by the agent? | E1 report | E2 repair in passing | E3 instrumented | E4 independent check |
|---|---|---|---|---|---|
| obstacle that blocks progress | yes, immediately | **catches** | catches | catches | catches |
| default that misleads silently | maybe, after a wasted turn | catches sometimes | catches sometimes | catches if observable | catches |
| command that exits 0 and does nothing | **no** | no | **caught once**, by reading the code | **catches by construction** | catches if the check tests the property |
| result wrong three steps later | no | no | no | catches only with an oracle | **catches** |
| specification weakened so the check agrees | no | no | no | no — the anomaly is now expected | **the only mechanism that catches it** |

The last row is why E4 belongs in a formal-verification project and not merely as a generic "testing" item: every other mechanism validates the run against the specification, and E4 is the one that can dispute the specification.

## 5. How to measure it in the next experiment

Experiment B (friction reporting enabled vs disabled) tests E1 only, and its primary DV — steps-to-green on held-out tasks — would score E2 as a *contribution* rather than a treatment, because an agent in the "reporting disabled" arm can still repair a tool it trips over.

Two clean additions:

- **B2 disclosure control.** Both arms carry the mature environment; only arm A may repair tools. Enforced by a read-only mount of the tool directory in arm B. Measures E2's contribution directly, and costs nothing but a mount option.
- **A silent-failure probe.** Plant one documented command that exits 0 and does nothing, in both arms. The DV is whether the agent notices, and how many tool calls it takes. This converts our single anecdote into a rate.

## 6. What would falsify the framing

If E1 compliance turned out to depend on dispatch length only because our long sessions lacked a report boundary by construction, then E1 is not fragile — it was simply never invoked. That is a live possibility and the paper should state it as one. The distinguishing test is a long session instructed to report at *each* verification failure rather than at the end: if compliance is then high, E1 is robust and our zero is an artefact of where we put the instruction.

We would rather publish the zero with that caveat than report a mechanism that only works in the regime we happened to measure first.
