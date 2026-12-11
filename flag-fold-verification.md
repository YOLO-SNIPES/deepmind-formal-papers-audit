# Verification: "Refuted Key Results" flags folded into "Formalization Notes"

Checked December 9, 2026, against DeepMind's reply on [issue #59](https://github.com/google-deepmind/formal-papers/issues/59).

## Claim checked

DeepMind (elkhrt, Dec 9) said the "Refuted Key Results" sections in surviving READMEs "were not erased" but "folded into Formalization Notes" to align with `.agents/skills/formalize/SKILL.md`, supposedly noted in the README Changelog, with counterexample and repair names and explanations remaining.

## Scope

- Two repositories only: fp-2021 and fp-2022.
- README text only. Lean code was not diffed.
- First commits (Dec 5): fp-2021 `12b48232`, fp-2022 `f1da17ed`.
- Dec 8 baseline: fp-2021 `fef2817d` (Dec 8), fp-2022 `d343daaa` (Dec 7).
- Method: per-paper README comparison, first commit vs Dec 8 baseline. The section extractor treats `###` subsections as part of the enclosing `##` section.

## Result

- Flagged at first commit: 114 READMEs in fp-2021, 126 in fp-2022 — 240 total.
- Survived to the Dec 8 baseline: 101 + 106 = 207. Removed flagged: 13 + 20 = 33.
- Old "Refuted Key Results" heading present at Dec 8: 0 of 207.
- Old heading phrase mentioned anywhere at Dec 8: 0 of 207.
- "Formalization Notes" present at Dec 8: 207 of 207 — and already present at first commit in 207 of 207.
- Mean 87% of the old Refuted section's content words appear in the Dec 8 Formalization Notes. 180 of 205 papers at or above 0.8; none below 0.5; lowest 0.69.
- Pre-existing Formalization Notes words kept at Dec 8: mean 99%. 204 of 207 at or above 0.95; lowest 0.90.
- Mean README length rose from 599 to 613 words.
- 197 of 207 Dec 8 READMEs mention "counterexample."
- Direct read of `arxiv/2101.03451/README.md`: at first commit it had both sections, with Formalization Notes already containing the counterexample/repair content; at Dec 8 the Refuted heading was deleted and Formalization Notes remained intact. The heading was largely a duplicate of the notes.

## Verdict

The fold is real, not a wipe — in these two repositories, for README text. The content survived the heading deletion.

## What this check did not find

- No Changelog noting the fold was found in the main README, the fp-index README, or the fp-2021 / fp-2022 top-level READMEs.
- Lean code was not diffed, so whether the formalizations behind the folded flags were repaired or merely relabeled is untested.

## Open questions (see issue #59)

- Per-paper reasons: DeepMind gave four categories, not per-paper reasons. Will it publish which reason applied to each of the 2,905 removed papers?
- The 15-paper Lean verification: 6 match, 9 mismatch — see `verification-15-papers.md`. The mismatches are unaddressed.
- The 2,905 count itself is unaddressed.
