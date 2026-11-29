# Licensing

**The report** — `REPORT-001-v4.pdf`, `.tex`, `.md`, `BRIEFING.md`, `METRICS.md`,
`LEAN-REVIEW.md`, `BEHAVIOUR-ANALYSIS.md`, `CORRECTIONS-LOG.md`, `LITERATURE-REVIEW.md`,
and everything under `figures/` — is released under **Creative Commons Attribution 4.0
International (CC BY 4.0)**. You may copy, redistribute, adapt and build on it for any
purpose, including commercially, provided you attribute 17 of 12 Research and cite this
report. Full text: https://creativecommons.org/licenses/by/4.0/legalcode

**The code** — every `.py` and `.sh` file in this package, and the datasets in `data/` —
is released under the **MIT Licence**. Permission is hereby granted, free of charge, to any
person obtaining a copy of this software and associated documentation files, to deal in the
Software without restriction, including without limitation the rights to use, copy, modify,
merge, publish, distribute, sublicense, and/or sell copies, subject to the condition that
the copyright notice and this permission notice are included in all copies. THE SOFTWARE IS
PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND.

**Session transcripts** are released under CC BY 4.0 alongside the report, with the
redactions described in `RELEASE-README.md`. They are records of machine-generated work
directed by a human operator; they contain no third-party personal data.

## Third-party material

`provenance/lark-loom-v0.patch` is a diff against **LARK** (arXiv:2611.02028). It is
distributed unmodified, for reproducibility, and remains subject to the upstream project's
licence. It is a patch, not a redistribution of LARK: cloning the base commit and applying
it is the only intended use.

## The vendor artifact

The commercial model package underlying the test kernel is **not distributed** here: no kernel
text, no weights, no rendering of that package is included. What the transcript does contain is
the generated Lean certificate the project's own renderer produces from that package, together
with the proofs the session wrote against it.

Three things are distinct and this package does not merge them: the vendor's original material
(not included), generated representations derived from it (the certificate, present in the
transcript), and the independently authored proofs (`ZeroStateValue.lean`, `Main.lean`'s proof
terms). **No licensing conclusion is drawn from the absence of the vendor's source text.** A
generated representation may or may not carry restrictions depending on what the renderer
preserves and on the original terms, and the project records that licence as unsettled. Anyone
reproducing the pipeline end to end needs the vendor artifact and their own reading of those
terms.

## What is deliberately not free

Model weights are not distributed (identified by hash only), and neither is the 4.1 GB
pinned verifier checkout (reproducible from the patch and base commit in `provenance/`).
Neither is withheld for commercial reasons; both are reproducible and too large to ship.
