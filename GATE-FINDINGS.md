# research-gate findings on this report

`research-gate check .` passes with **no blocking defect** as of 2026-12-05. The published
tree originally produced 18 findings; this file records what each was and how it was closed.
The corrections are entries 21-24 in `docs/CORRECTIONS-LOG.md`.

## Closed publication and registry findings

1. **README and manuscript reference counts (closed as a binding error, not a manuscript
   defect).** `README.md:78` says "16 references, each verified against the arXiv API" about
   `docs/LITERATURE-REVIEW.md`; Appendix C of the paper lists fourteen works. Both statements
   are true of their own population. The gate had bound `readme.refs_claimed` to
   `raw.bib_items` (Appendix C), so it compared 16 with 14. The measurement now carries a
   review note naming the two populations; `paper.refs_n` remains 14, and the README text is
   unchanged.
2. **Cost components (7 rows, `cost.*`).** The published four-decimal components implied
   737,000 output tokens against 737,717 in `data/tokens_by_model.json`. They are recomputed
   from the token counts at six decimal places: flash $0.3555 + $0.885260 + $0.994524 =
   $2.235284; pro $0.423096 + $0.606549 + $0.686214 = $1.715859; total $3.951143, reported
   as $3.95. The manuscript, claims, measurements and release hashes were updated together.
3. **Friction category figures (6 rows, `fr.*`).** The paper's 35 self-classified items
   (16/8/6/5) and 34 prose items did not partition the 69-item registry. The corrected
   sentence reports the registry: 41 classified (23 unclear direction, 9 surprising default,
   9 missing tooling) and 28 prose. The instruction lag is 44.0 h, not 17 h. The unsupported
   "5 prompt defect" bucket was removed, and the printed "sixteen traceable" count is now
   registered as `fr.traceable` rather than being accidentally bound to the missing-tooling
   count.
4. **Release hygiene (4 rows).** Revisions 1-4 were named in `supersedes` but no archived
   copy was in this repository. They are now archived under `release/v1` through
   `release/v4` (Markdown, LaTeX and PDF), listed in the release manifest, and the
   `supersedes` entries are retrievable. Revision 5 is the current release. A separate
   release row was post-publication drift: the series-table commit changed `README.md`
   after the manifest was written. The manifest now pins the current README; the text did
   not change for the gate.
5. **References layer (1 unavailable).** There is no per-reference evidence record, so the
   layer reports `UNAVAILABLE` rather than 14 orphan failures. This is not a pass; it is the
   layer saying what it could not check.

## What still needs a human

The gate reports 249 review-required items. They are recorded evidence, claims and protocol
judgements, not arithmetic failures. Run `research-gate coverage .` for the list.

## Original note (kept for the record)

The first gate run over the published tree reported 18 failures: 7 cost rows, 6 friction
rows, the README/reference binding, and four superseded-revision rows. A later run added
the stale README release hash described in item 4. Each was classified
rather than waived. Corrections to any of them are welcome as issues or pull requests.
