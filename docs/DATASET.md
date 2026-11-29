# DATASET — the canonical freeze for every published number

**Problem this solves:** three snapshots of the same corpus were quoted in the first drafts (5,312 / 5,318 / 5,325 turns) and one cutoff was written as `14:53Z` when it was 14:53 EST. Every number a peer reviewer might challenge must come from one file, at one cutoff, extracted by one command.

## 1. The freeze

| parameter | value |
|---|---|
| **cutoff** | **2026-11-28T19:53:00Z** (14:53 EST — the moment `metrics.json` was written) |
| session store | `[session]--home-user-projects-lean-kernel--/` (3 top-level) + `[session]subagents/` filtered to `cwd == [home]projects/lean-kernel` (73 files) |
| extractor | `session_metrics.py` (per session) + `tokens_by_model.py` (per model) |
| commit cutoff | 2026-11-28T13:06Z (162 commits) |
| deployment facts | read back from the card at 2026-11-28T15:00Z |

**At this cutoff:** 5,312 assistant turns, 6,133 tool calls, 20.71 M input, 6.83 M output, 533.81 M cacheRead, 57 compactions, 443,483 peak context.

**Drift, measured rather than argued:** re-extraction at 19:54Z gives 5,318 turns, at 20:36Z gives 6,032. The corpus is a live system; the numbers move. Any publication must say "5,312 at 2026-11-28T19:53Z" and nothing shorter.

## 2. Dataset overlap — the number a reviewer will ask for

The Qwen proof session (`01a221ff…`) is a **subagent session inside the aggregate**, not a separate dataset:

| quantity | in the Qwen session @19:53Z | share of the project aggregate |
|---|---:|---:|
| assistant turns | 1,289 | **24.3 %** |
| output tokens | 2.05 M of 6.82 M | **30.1 %** |
| cacheRead | 40.4 M of 533.4 M | 7.6 % |

So a quarter of the headline turn count and nearly a third of the generated tokens come from one 8-hour run by one local model. **Quote it both ways.** "5,312 turns across 76 sessions, of which 1,289 are one 8-hour local run" is the honest sentence; "5,312 turns" alone invites the wrong inference about breadth.

Aggregate **excluding** that session: 4,023 turns, 4.77 M output.

## 3. The three numbers that were wrong, and why

| published | correct | cause |
|---|---|---|
| cutoff "14:53Z" | 19:53Z | local mtime mistaken for UTC; at 14:53Z the aggregate is 4,365 turns, so the stated cutoff did not bracket the stated total |
| "749 metered / 748 prepaid" | 903 / 594 | halved 1,497 instead of counting per provider |
| "8.3 h" Qwen runtime | 8 h 28 min | rounded hours, then rounded again |

All three are the failure mode the project's own trap 20 names: **a figure computed by hand from a convenient intermediate rather than by script from the primary file.** The fix is procedural, not clerical: the commands in §1 are the only sanctioned source, and the analyser refuses a cutoff.

## 4. Extraction commands (copy these, do not improvise)

```bash
cd [home]projects/lean-kernel
python3 tmp/casestudy/session_metrics.py  > tmp/casestudy/metrics.json
python3 tmp/casestudy/tokens_by_model.py  > tmp/casestudy/tokens_by_model.json
python3 tmp/casestudy/extract_friction.py
python3 tmp/casestudy/enrich_friction.py
python3 tmp/casestudy/build_friction_report.py
```

`session_metrics.py` and `tokens_by_model.py` currently read every record in the file. To reproduce the freeze exactly, filter on `timestamp <= '2026-11-28T19:53:00Z'` — the per-session scripts honour a `CUTOFF` environment variable in the version shipped in `raw-evidence/`; the versions in this directory do not, which is itself a defect worth fixing before publication.

## 5. What is *not* frozen, and must be labelled as live

- The Qwen session is **still running** at every snapshot. Its final numbers are whatever it ends with; `FINAL-SNAPSHOT.md` carries the last observation and must be regenerated at the true end.
- Host power readings, `/v1/models` output and the deployed program hash were read live and will drift; each is stamped with its read time.
- Electricity remains an estimate at ±50 % and no amount of re-extraction changes that — it needs metering.
