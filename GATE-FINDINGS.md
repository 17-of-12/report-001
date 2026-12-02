# research-gate findings on this report

`research-gate check .` runs in CI and currently **fails with 18 findings**. They are
published rather than suppressed, because a verification framework that only reports on trees
that pass is not a verification framework. Each is classified; none has been waived.

Result: 931/1370 checks verified, 18 failed, 3 unavailable, 229 review-required, 189 waived.

## Publication defects (should be corrected in a revision)

1. **README and manuscript disagree about the reference count.** `README.md:78` says "16
   references, each verified against the arXiv API"; `paper/REPORT-001-v5.tex:880` says "All
   fourteen works were verified" and lists fourteen.
2. **Cost components do not recompute from the published token counts** (7 rows, `cost.*`).
   The components sum exactly to the published total ($0.3555 + $0.8844 + $0.9945 = $2.2344),
   so the arithmetic is internally consistent, but $0.8844 implies 737,000 output tokens
   against 737,750 in `data/tokens_by_model.json`. A 0.1% difference is the signature of a
   different aggregation, and §11.1 does not say which one was used.
3. **Friction category figures cannot be reconciled** (5 rows, `fr.*`). §4.1 reports 35
   self-classified items as 16 missing tooling / 8 misleading default / 6 unclear direction /
   5 prompt defect. The in-tree registry of 69 items holds 23 unclear directions, 9 surprising
   defaults, 9 missing tooling, 17 unspecified and 11 single-item labels, plus a
   `category_norm` field that relabels 28 of them. No partition yields 16/8/6/5.

## Release hygiene (4 rows)

Revisions 1–4 are named in `supersedes` and are not retrievable from this repository. The
release layer treats that as a defect because a correction that deletes what it corrects is not
a correction. Archives exist outside the repository (`REPORT-001-v2..v4`); publishing them, or
recording where they live, would close these four.

## Not findings

The `eng.tte_after_nov25_claim_max` row in an earlier conversion was a **conversion error**, not
a defect here: the claim "1–2 calls after 25 November" is about time to first read, and the
conversion bound it to a max over time-to-edit. Removed rather than rebound, because the data
records that quantity for every session and not for the dispatched subset.

Corrections to any of the above are welcome as issues or pull requests; the registries are
generated, so the fix belongs in `scripts/convert_report001.py` in
[research-gate](https://github.com/17-of-12/research-gate) if the number is right and the
binding is wrong, or in this repository if the number is wrong.
