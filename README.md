# DeepMind Formal Papers: Audit of Removed Papers and Lean Statement Verification

Independent audit of DeepMind's Formal Papers release (December 2026), prepared December 9, 2026.

## What's here

- `deepmind-removed-papers.md` — 2,905 papers verified removed from the Formal Papers repos, every one named with title, authors, repo/year, and file path. Verified by comparing git trees across three snapshots: launch (Dec 5), Dec 8 baseline, and Dec 9 HEAD.
- `deepmind-formal-papers-audit.pdf` — the formal audit (249 pages): title page, executive summary, the dump, the removed-papers audit, Lean statement verification with full reasoning per paper, license, sources and credits, and Appendix A with all 2,905 entries.
- `verification-15-papers.md` — Lean statement verification of 15 papers: 6 match, 9 mismatch. In the nine, the Lean formalization faithfully encodes the paper's literal statement, then proves it false — a counterexample — alongside a repaired theorem that is a different statement. Not translation errors.
- `deepmind-removed-papers-why.md` — hypothesis test of why the 2,905 papers were removed: license cleanup contradicted, topic skew supported, deliberate purge contradicted, refuted-flag enrichment supported, author targeting contradicted. Ends with a prediction, labeled as prediction, not fact.
- `flag-fold-verification.md` — verification of DeepMind's fold claim: in fp-2021 and fp-2022, 207 flagged READMEs survive to Dec 8; the "Refuted Key Results" heading is gone in all 207, but on average 87% of the old section's words survive in "Formalization Notes" and pre-existing notes are 99% intact. No Changelog noting the fold was found. Lean code was not diffed.

## Related repositories and organizations

Audited source: [google-deepmind/formal-papers](https://github.com/google-deepmind/formal-papers) and its period repositories (`formal-papers-2024`, `formal-papers-2025`, and the rest), @google-deepmind.

Built on: [Lean 4](https://github.com/leanprover/lean4) (@leanprover), [Mathlib](https://github.com/leanprover-community/mathlib4) (@leanprover-community), [TauCeti](https://github.com/TauCetiProject/TauCeti), [cslib](https://github.com/leanprover/cslib).

## Key numbers

- Launch: 27,324 papers (repos' own first commits). Dec 8 baseline: 25,024. Now: 25,017.
- Total different papers that ever appeared: 27,922.
- Removals skew recent: 2,444 of 2,905 from 2023–2026.
- No reason for any removal is given anywhere in the repos. Update commits say only "(-N removed, M updated)".
- Fold check (fp-2021 + fp-2022): 207 flagged READMEs survive to Dec 8; 87% of Refuted words survive in Formalization Notes; 99% of existing notes kept; no Changelog found.

## Limits

- Lean was not executed. Verdicts rest on reading statements and proofs; counterexamples were hand-checked.
- The sift checked 2024–2026 titles (13,270), the PaperLib tree (84,018 files), targeted phrase searches, and 15 candidates in depth. The 2004–2023 papers were not title-scanned.
- Why any paper was removed is unverified. This audit lists which papers, not why.
- DeepMind's README states formalizations were generated autonomously by AI, every entry agent-reviewed only, no human review, authors not contacted, and only permissively licensed works were formalized.
- The fold check covered README text in fp-2021 and fp-2022 only. Lean code was not diffed, so whether folded formalizations were repaired or merely relabeled is untested.
