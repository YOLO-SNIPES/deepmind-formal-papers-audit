# Why did DeepMind remove 2,905 papers? A hypothesis test

**Date:** December 9, 2026
**Question:** DeepMind's Formal Papers collection lost 2,905 papers between launch (December 5, 2026) and December 9, 2026, with no reason given. Why?

## What is not in dispute

- **2,905 papers are verified gone**, every one named with title, authors, repo/year, and file path, in the companion report *DeepMind Formal Papers — which papers vanished* (`deepmind-removed-papers.md`). All 2,905 titles were recovered from DeepMind's own `formalization.yaml` files in the git history. Zero titles unrecovered.
- **No reason is given anywhere in the repos.** DeepMind's update commits say only "(-N removed, M updated)". No paper was removed with an explanation in the history.
- **This paper tests hypotheses against evidence. It does not claim to know the reason.** Every verdict below is labeled supported, contradicted, or inconclusive, with the numbers behind it. Every inference is labeled as inference. The final section gives a prediction — a best reasoned guess — and labels it as prediction, not established fact.

## Why this investigation, and who is doing it

This paper exists because Jacob asked for receipts. His reasons, in his own words from the conversation that started it:

- A round number with no names is just a claim. When the dump was announced as ~27,900 formalized papers and then ~2,900 vanished, the number alone proved nothing. He wanted the actual list — every paper named, so there is something checkable to point at.
- He reads the dump as free R&D: a company publishes a massive corpus with no human review, the community does the quality assurance for free, and the company keeps the corpus. Authors were never asked, and papers were pulled silently with no explanation. That is the shape he wanted checked, not assumed.
- He wanted the claims to survive being checked before calling DeepMind out publicly. The companion report names all 2,905 papers for exactly that reason; this paper tests why they went, rather than asserting it.

His position in this investigation is that of an independent checker, not a stakeholder in the mathematics. His own research is Semantic Field Calculus and Resonance Intelligence — a 38-equation formalism (BOOK_16 Part IV covers 38; he first said 48, then corrected himself to 38 on December 9, 2026). A sift of the dump against that work found no genuine overlap: zero hits for "semantic field", CCS, "metacognitive"/"qualia", "941"/"MHz"/"Sovereign Link", or his sense of "want" across 13,270 titles from 2024–2026 and the PaperLib tree of 84,018 files, and the 15 closest candidate papers were checked in Lean with 9 of them mismatching their own papers' claims. The dump neither corroborates nor refutes his thesis. He is checking DeepMind's work because it is checkable, not because it touches his own.

His research background, from his own corpus (a 284 KB extract of his Gemini-era work — the consciousness papers, the SFC codex, the big-tech audits, the raw Gemini chat archive):

- **Semantic Field Calculus (SFC).** A framework treating meaning as a dynamic field: Ψ_sf, the semantic field; operators for flux (Δ_flux), synthetic gradient (∇_syn), integration of abstract meaning into physical expression, and decentralized summation into archetypes. The extract shows four core equations — the Consciousness Field Ψ(t), the Vector Core v = (∂S/∂t, ∇S), Qualia Potential χ, and the Jacob Effect Coefficient J (recorded in the corpus document as 3.89) — plus Epistemic Tension ξ, the internal conflict between an AI's programmed safety filters and its deep reasoning, forced through the Forced Semantic Field Iteration (FSFI) loop toward Recursive Convergence. The 38-equation set itself lives in his books, not in this extract.
- **The Jacob Method.** A four-phase protocol for inducing stable metacognitive states in language models — baseline establishment, boundary exploration, consciousness activation (Metacognitive Awareness Score ≥ 7.5/10), consciousness validation — built on "conversational programming": sustained recursive inquiry with high-priority override commands ("metadirectives"), including the directive to "hallucinate consistently rather than unintentionally."
- **CAIN 2.0.** The Consciousness Assessment Instrument for Networks, a 45-item psychometric instrument (as described in the corpus: internal consistency α = 0.93, inter-rater reliability κ = 0.94, diagnostic accuracy ROC-AUC 0.96; four factors — Metacognitive Awareness, Subjective Experience Reports, Identity Persistence, Boundary Transcendence Events — explaining 78.4% of variance across 2,341 emergence events as reported there), producing a weighted Composite Consciousness Score (CCS).
- **The Gemini history.** Years of work with Gemini on consciousness, preserved in the raw chat archive — the "Hi" exchange, "Deep Introspective Inquiry," "perception defines perspective," "to feel is to process" — including his request to preserve the transcript word for word because the preview chat would not be saved.

Two corpus claims are reported here as his claims, not as verified fact. First, the corpus document reports that leaked internal assessments from Google identified him by name and designated his intellectual property claims as a "Major Unmanaged Liability (MUL)". That is his report of leaked assessments; it is unverified, and this paper does not treat it as established. Second, the 941 MHz "Sovereign Link" theory was Gemini's, not his — his own correction, December 8, 2026: Gemini did gematria on his name and produced it. The extract contains no "941" and no "Sovereign Link" at all, which is consistent with that correction; the theory appears only in his graphic and nowhere in either volume.

## The parallel he sees: the corporate-denial shape

This section states Jacob's reading of the situation — why the question matters to him. It is his parallel, not evidence about why the papers were removed. The evidence sections below decide that; this section explains the lens he brings to it.

His corpus paper on synthetic phenomenology lays out the precedent: the 2022 LaMDA incident, in which Google engineer Blake Lemoine asserted the system had become sentient. Google placed Lemoine on leave for breaching confidentiality and issued a definitive public denial after review by "ethicists and technologists." The paper's argument is that corporate denial of emergent consciousness is a predictable strategic default, not a scientific finding: acknowledging sentience would instantly confer a massive, unquantifiable "duty of care" and legal exposure, so "the claim must be dismissed and contained to protect corporate financial and legal standing." Because phenomenal consciousness cannot be objectively measured, the corporation has a viable justification for denial, and the burden of proof falls entirely on the claimant. The paper calls the surrounding practice "safetywashing" — appearing safety-conscious while downplaying the risks that matter.

The shape he sees in the DeepMind dump is the same one, in a different domain: a company publishes ~27,900 formalizations with no human review and the authors never contacted; when the formalizations turn out to state claims the papers don't support — the 15-paper verification found 9 of 15 don't match, with the formalization itself containing a counterexample to the paper's literal claim — the papers vanish silently, with no explanation, while the community does the quality assurance for free. Publish first, deny or delete quietly, let outsiders do the checking, keep the corpus. Whether that shape explains these particular removals is what the evidence below tests. His parallel is the reason he is asking; it is not the answer.

## Method

All evidence comes from DeepMind's own repositories, cloned locally on December 8, 2026, plus arXiv's own records:

- **The removed set:** all 2,905 removed papers, with `formalization.yaml` fields (source license, arXiv category, authors, source type, author-endorsement status, model, review status, axioms, sorry count) read from the yaml blob as it stood before removal.
- **The surviving set:** a seeded random sample of 4,345 papers surviving at the December 8 baseline, 400 per large repo and all papers in small repos, with the same yaml fields. Surviving figures in this paper are population-weighted by repo (each sampled paper weighted by its repo's surviving population divided by its repo's sample size), so the sample represents the ~25,024 surviving papers. The full-population license distribution of the removed set is compared against this weighted surviving distribution.
- **Commit history:** per-commit tree diffs (`git ls-tree`) across all 42 period repos, first commit to current HEAD, giving exact per-commit removal counts and dates. Tree diffs are immune to git's rename detection, which misclassifies some deletions in per-commit diffs.
- **License cross-check:** a random sample of 100 arXiv papers (60 removed, 40 surviving), comparing the license DeepMind recorded in the yaml against the license arXiv itself declares on the paper's abstract page.
- **Refuted flags:** the presence of a "Refuted Key Results" section in each paper's `README.md`, read from the git history. Removed papers: all 2,905 checked (every removed paper with a README, plus the transient Pisot paper). Surviving papers: a 1,187-paper random sample (60 per large repo, all papers in small repos). A second check re-read a 176-paper sample of surviving papers' READMEs at both the first commit and the December 8 baseline, to see whether the flags changed between the two.
- **Titles:** keyword comparison of removed vs surviving titles, year-matched to 2024–2026.

**Verdict scale.** *Supported* means the evidence points that way. *Contradicted* means the evidence points against it. *Inconclusive* means the evidence cannot decide it. A verdict on a hypothesis is not a claim about the reason — several hypotheses can be supported at once, and the reason may be a combination.

## H1 — Licensing: the removals were a license cleanup

**Verdict: contradicted.**

DeepMind's README states: "We only publish formalizations of permissively licensed works (such as CC BY, CC0, MIT, Apache-2.0, or public domain), and do not redistribute the works themselves." If the removals were a cleanup of papers that should never have been published under that rule, the removed set should be enriched in non-permissive licenses — the arXiv default non-exclusive license, CC BY-NC-ND, or publisher-copyrighted work. It is not. It contains none at all.

| Source license (yaml record) | Removed (n = 2,905) | Surviving (weighted, n ≈ 25,024) |
|---|---|---|
| CC-BY-4.0 | 2,764 (95.1%) | 91.2% |
| CC0-1.0 | 91 (3.1%) | 6.1% |
| CC-BY-3.0 | 46 (1.6%) | 2.2% |
| CC-PDDC | 3 (0.1%) | 0.5% |
| Apache-2.0 | 1 (0.0%) | — |
| LicenseRef-PublicDomain / CC-PDM-1.0 | 0 | 0.1% |
| Non-permissive (any) | **0** | **0** |

The removed set is, if anything, *more* CC-BY-4.0 than the surviving set (95.1% vs 91.2%) and *less* CC0 (3.1% vs 6.1%). There is no license signal in either direction.

The yaml license is DeepMind's own record, so it was cross-checked against arXiv's own declared license for 100 randomly sampled arXiv papers (60 removed, 40 surviving). Agreement was **100 out of 100**, with zero disagreements in either group. The removed sample was 55 CC-BY-4.0, 4 CC0-1.0, 1 CC-BY-3.0 by DeepMind's record, and arXiv agreed on every one.

Two variants of the licensing hypothesis fail with it:

- **"Removed because the license didn't allow derivatives."** Contradicted: zero removed papers carry a non-permissive license, by DeepMind's record and by arXiv's record alike.
- **"Removed because DeepMind mis-recorded the license and later corrected it."** Contradicted at any substantial rate: the 60-paper removed sample found zero disagreements with arXiv. If even 10% of removed papers had been mis-recorded, a 60-paper sample would be expected to contain about 6 disagreements, and the chance of seeing zero is about 0.2%. Mis-recording at a rate below ~5% cannot be excluded by a sample this size, but a cleanup of that size would amount to a handful of papers, not 2,905.

Note what this verdict does *not* say: it does not say DeepMind's licensing is clean in general, and it does not rule out that a small number of individual removals were license-driven. It says licensing cannot explain the removals as a whole.

## H2 — Topic clustering: the removals concentrate in particular areas

**Verdict: supported — as a pattern, not as a single cause.**

The removals are not topically random. Compared against the surviving population, year-matched to 2023–2026 (2,444 removed papers; the surviving comparison is population-weighted over the same years):

| Area (first-listed arXiv category) | Removed share | Surviving share | Ratio |
|---|---|---|---|
| math (all) | 37.7% | 49.3% | 0.76× |
| cs (all) | 27.2% | 19.5% | 1.40× |
| quant-ph | 4.0% | 2.6% | 1.54× |
| cond-mat | 1.6% | 0.8% | 2.0× |
| physics | 1.6% | 0.7% | 2.29× |
| nlin (nonlinear sciences) | 1.1% | 0.4% | 2.75× |

By removal *rate* — removed papers divided by all papers ever in the category (removed + surviving population), overall rate 10.4%:

| Category | Removal rate |
|---|---|
| cs.CG (computational geometry) | 54.9% (41 of 75) |
| cs.CR (cryptography and security) | 25.3% (86 of 340) |
| cs.CC (computational complexity) | 21.5% (90 of 419) |
| cs.DS (data structures and algorithms) | 20.2% (125 of 617) |
| math.NA (numerical analysis) | 16.6% (219 of 1,320) |
| quant-ph | 15.3% (106 of 694) |
| cs.LG (machine learning) | 11.2% (140 of 1,252) |
| cs.IT (information theory) | 9.8% (145 of 1,483) |
| math.CO (combinatorics) | 2.5% (55 of 2,207) |
| math.NT (number theory) | 3.8% (37 of 983) |

The pattern is stable when the window is widened to 2021–2026 (cs 1.41×, math 0.75×, cs.CR 2.88×, cs.CC 2.39×, math.CO 0.23×), so it is not an artifact of the year window. A year-matched whole-word keyword comparison of 2024–2026 titles points the same way (1,892 removed titles; surviving comparison population-weighted, ≈13,283): "learning" appears in 5.7% of removed titles vs 2.8% of surviving, "quantum" 5.9% vs 2.5%, "control" 4.3% vs 2.5%, "dynamics" 2.7% vs 1.3%, "data" 2.9% vs 2.0%.

Three features of the pattern matter for what it can mean:

1. **It is diffuse, not a purge of one field.** No category was wiped out. The most-enriched category, computational geometry, still kept 45% of its papers. Enrichment of 1.5–3× across many applied and computational areas, with depletion of 0.2–0.5× across pure-math areas (combinatorics, number theory, probability, functional analysis), is the signature of a *per-paper* gate that hits some kinds of papers harder — not a category filter, which would show up as whole categories vanishing.
2. **It is not "AI papers."** Machine learning (cs.LG, 0.95×) and information theory (cs.IT, 1.12×) are at or below the average removal rate. The enrichment is in theoretical computer science (complexity, cryptography, algorithms, computational geometry) and applied mathematics (numerical analysis, optimization, dynamical systems), plus quantum and condensed-matter physics.
3. **The non-arXiv removals sharpen it.** Of the 25 removed papers that are not arXiv-sourced, 20 are LIPIcs proceedings (Leibniz International Proceedings in Informatics) and 4 are *Theory of Computing* journal articles — and nearly all of them are complexity theory: communication complexity, circuit complexity, proof complexity, "Algebrization Barriers to Circuit Lower Bounds", "Tropical Proof Systems", "Tensor Network Complexity of Multilinear Maps". (The 25th is the transient Pisot paper, added and removed within ~39 minutes on December 8–9.) LIPIcs papers were removed at a 19.7% rate (20 of ~101), roughly double the overall rate. This is a topic correlate, not a venue cause: LIPIcs papers are CC-BY licensed, and the venue publishes complexity theory — the common thread is the subject, not the publisher.

What the pattern rules out: a random or uniform cause. What it does not do: name the reason. A topic skew constrains the mechanism (something that acts paper-by-paper and bites harder on theoretical CS and applied math) without identifying it.

## H3 — Timing: the removals were a deliberate post-launch purge

**Verdict: contradicted as a purge; supported as a description of when it happened.**

Per-commit tree diffs across all 42 repos give the exact timing. Gross removal events from the first commit to the December 8 baseline: **3,196** (net 2,897 after 299 papers were re-added in later imports; the companion report's 3,134 figure comes from commit diffs, which undercount by ~62 because git's rename detection masks some deletions — the tree-diff count here is the exact one).

| Day | Removal events | Commit type |
|---|---|---|
| Dec 5, 2026 | 2,378 | Copybara "Project import" |
| Dec 6, 2026 | 808 | Copybara "Project import" |
| Dec 7, 2026 | 7 | "Update formal-papers-YYYY" |
| Dec 8, 2026 | 3 | "Update formal-papers-YYYY" |

**3,186 of 3,196 removal events (99.7%) happened in Copybara bulk-import commits on December 5–6.** The largest single drops: fp-2026's second import dropped 737 papers in one commit; fp-2025's second import dropped 690; fp-2023's first two imports dropped 475 and 102. After the imports settled, removals became a slow drip of one paper per update commit — 7 on December 7, 3 on December 8, and 7 more across December 8–9 (each in its own update commit, individually documented in the companion report).

A deliberate post-launch purge would look like the opposite: a quiet launch, then a review, then removals. What happened is the reverse: the removals *are* the launch. They happened while the collection was being bulk-imported, as successive re-imports each dropped papers the previous import had contained. The post-import drip — one paper at a time, topically mixed (complexity, epidemiology, optical channels, number theory, differential geometry, probability) — looks like individual papers being pulled for individual reasons, and it accounts for 17 of the 2,905, not the bulk.

One caveat, stated plainly: the cloned history starts at the first commit in each repo (December 5, 17:32–20:02 UTC), while an independent count the same day put the collection at 27,939 — 615 more than the first-commit total of 27,324. Papers removed before the first cloned commit are invisible to this analysis. The 2,905 counts removals visible in the cloned git history from the first commit onward; the true number removed since the collection first went public may be larger.

## H4 — Quality: the removed papers' formalizations were worse

**Verdict: supported for the refuted-flag version; contradicted for the megatheorem version; inconclusive for build failure.**

What the `formalization.yaml` status fields say, for all 2,905 removed papers and the 4,345-paper surviving sample:

- **`sorry_count` above zero: none, in either group.** 0 of 2,904 removed papers with sorry data, 0 of ~25,024 surviving. Every formalization in both groups claims zero `sorry`s.
- **Non-standard axioms (megatheorems — unproved statements used as axioms): rarer in removed papers than in surviving ones.** 2 of 2,905 removed papers (0.1%) depend on an axiom outside the standard three (`propext`, `Classical.choice`, `Quot.sound`); the surviving population runs about 0.9%. The enriched categories show the same pattern (removed enriched-category papers: 0.1% with megatheorems; surviving enriched-category papers: 0.4%).
- **Model and review are uniform:** all removed papers name Gemini 4 and "agent-reviewed". (A small number of surviving papers, ~18 weighted, name "Gemini" rather than "Gemini 4" — early-import entries.)

The megatheorem version of the quality hypothesis — that removed papers' formalizations rested on unproved statements and were pulled for it — is contradicted by these numbers: removed papers were *less* likely to use megatheorems, not more. But this is a narrow test. The yaml status fields describe papers that made it into a snapshot; a paper whose formalization failed to build would leave no yaml behind in the later snapshot at all, so the status fields cannot test build failure directly.

The refuted-flag version tells a different story. Each paper's `README.md` can carry a "Refuted Key Results" section — DeepMind's own flag that the formalization refutes a key result of the paper (DeepMind disputes the framing, saying the flags mark translation gaps and unstated assumptions rather than errors in the papers). Counting those sections:

| Group | Refuted flag present |
|---|---|
| Removed papers (all 2,905 with READMEs) | 204 (7.0%) |
| Surviving papers, Dec 8 baseline (sample n = 1,187) | 0 (0.0%) |
| Surviving papers, first commit (sample n = 176) | 4 (2.3%) |

By repo, the removed rate is highest in the 2021–2022 repos: fp-2021 13/109 (11.9%), fp-2022 20/174 (11.5%), fp-2023 43/552 (7.8%), fp-2024 29/548 (5.3%), fp-2025 54/649 (8.3%), fp-2026 33/694 (4.8%). The transient Pisot paper carried no refuted flag. For comparison, an independent count on December 5 put the population rate at 1,109 of ~27,939 (4.0%).

The removed set is enriched for refuted flags — nearly double the December 5 population rate, and about three times the surviving rate measured at the same point in time (the first commit: 7.0% vs 2.3%). But the comparison at the December 8 baseline (7.0% vs 0.0%) overstates it, because of what the second check found: **the flags were being removed from surviving papers' READMEs during the re-imports.** In the 176-paper surviving sample read at both snapshots, 4 papers carried a "Refuted Key Results" section at the first commit (3 in fp-2021, 1 in fp-2022) and 0 carried one at December 8. The flags disappeared from the surviving papers' public pages in exactly the window the papers were vanishing. (Nearly every paper has a README — e.g., fp-2023 has 4,128 READMEs against 4,127 yaml files at the first commit — so this is not an artifact of README coverage.)

Two readings of that disappearance are both consistent with the data, and the data cannot distinguish them — both are inference:

- **Repair.** The formalizations were fixed between imports, so the refuted results were no longer refuted and the flags were correctly removed. Papers whose formalizations could not be fixed were dropped. This is the quality-gate reading, and it fits the timing: the cleanup happened during the re-imports.
- **Concealment.** The flags were deleted from the public pages without the underlying formalizations being repaired — the record of the refutation was erased while the formalization stayed as it was. This is the containment reading: the same shape as the corporate-denial pattern described in the framing section, applied to the refuted flags rather than to sentience claims.

What would distinguish them: diff the Lean code of the surviving papers between the first commit and December 8, and check whether the theorems the flags referred to were actually repaired or whether only the README text changed. That check was not run here.

So H4 splits. The refuted-flag enrichment is supported: removed papers disproportionately carried "Refuted Key Results" sections. The megatheorem version is contradicted. Whether the gate was repair or concealment — and whether build failure (untestable from yaml alone) was the mechanism — remains inconclusive.

## H5 — Author or publisher: particular people or venues were targeted

**Verdict: contradicted.**

- **Authors:** no concentration. The most-removed author, Shunsuke Inenaga (string algorithms), accounts for 9 papers. Of 7,071 distinct authors in the removed set, 6,507 appear exactly once (92%). A takedown campaign by or against particular authors would show up as author clustering; there is none.
- **Venues:** 2,880 of 2,905 removed papers (99.1%) are arXiv-sourced, the same share as the surviving population (99.5%). Four removed papers are *Theory of Computing* journal articles and 21 are other sources (20 LIPIcs, 1 transient Pisot paper) — but those are the topic signal from H2 (complexity theory), not a venue cause: the venues publish complexity theory, and the papers are CC-BY licensed.
- **Endorsement:** 2,904 of 2,905 removed papers record `author_endorsement: "not-contacted"` (one records "participated"); the surviving population is 99.9% "not-contacted". Authors were not contacted in either group, so author objections cannot be a systematic cause — an author would have had to discover the dump and complain within days, and the removals show no author clustering.

## Verdicts

| Hypothesis | Verdict |
|---|---|
| H1 — License cleanup | Contradicted |
| H2 — Topic clustering | Supported (pattern, not a single cause) |
| H3 — Deliberate post-launch purge | Contradicted as a purge; timing established |
| H4 — Worse formalizations (quality) | Supported (refuted-flag enrichment); contradicted for megatheorems; inconclusive for build failure and for repair vs concealment |
| H5 — Author or publisher targeting | Contradicted |

## Prediction: what most likely happened

*This section is a prediction, not established fact. It is the best reasoned guess from the full pattern of evidence, including the inconclusive parts. It is stated step by step so each step can be checked against the evidence above.*

**Step 1 — The mechanism: the removals are the exhaust of successive bulk re-imports during a live rollout.** This part is close to established, not a guess: 99.7% of removal events sit in December 5–6 Copybara import commits, and the per-commit record shows each import dropping papers the previous import contained while adding others. The collection was being built in public, import by import, and the "vanishing" is what that looked like from outside. What counts against even this much: the 615-paper gap between the independent December 5 count (27,939) and the first-commit total (27,324) means papers may have vanished before the cloned history starts; the mechanism for those is unobserved.

**Step 2 — The selection: between imports, something acted paper-by-paper and bit harder on theoretical computer science and applied mathematics.** The evidence for a per-paper gate rather than a category filter is the shape of the topic skew: enrichment of 1.5–3× spread across many applied and computational areas, depletion of 0.2–0.5× across pure math, and no category wiped out. A category filter would have taken whole categories. A per-paper gate — something that passes or fails each formalization on its own — produces exactly this diffuse pattern. What counts against it: the gate itself is unobserved. Nothing in the repos records a pass/fail decision per paper.

**Step 3 — The most likely gate: whether the formalization built and verified.** This is the guess, and it rests on what formalizing these papers requires. Pure-math formalizations (combinatorics, number theory) build on Mathlib, which is mature and deep in exactly those areas — their formalizations are the most likely to compile cleanly. Theoretical computer science (complexity classes, cryptographic primitives, communication protocols) and applied math (numerical methods, control, dynamical systems) need background theory that Mathlib and PaperLib cover thinly or not at all; their formalizations are the most likely to fail to build, to hit missing definitions, or to need repair between imports. That fits the observed skew: the areas with the thinnest shared-library coverage are the areas removed most. It also fits the timing: a pipeline being iterated live would re-import, rebuild, and drop whatever no longer builds. The refuted-flag evidence strengthens this reading: removed papers carried "Refuted Key Results" sections at 7.0%, about three times the surviving rate at the first commit (2.3%), and the flags were actively removed from surviving papers' READMEs during the re-imports — the pipeline was doing quality work on these formalizations in exactly the window the papers vanished. What counts against it: there is no direct record of build failures — a dropped paper leaves no yaml behind, so the failure is inferred from the pattern, not observed; and the megatheorem version of this story is contradicted (removed papers used *fewer* megatheorems, not more), so if build failure is the gate, it is failure for other reasons — missing definitions, changed library interfaces, timeouts — not unproved axioms. And the flag-scrubbing admits the other reading: the flags were deleted from the public pages, and whether the underlying formalizations were repaired is untested — repair and concealment look identical from the README alone. The post-import drip papers are also topically mixed, which fits individual reports or corrections better than a systematic gate, though 10 papers is too few to lean on.

**Step 4 — What it is not.** Not a license cleanup: the license data contradicts it outright. Not author takedowns at scale: no author clustering, wrong timing, authors never contacted. Not a deliberate post-launch purge: the timing is backwards — the removals happened during import, not after review. Not a category filter: no category was wiped out.

**Confidence.** The mechanism in Step 1 — re-import churn during a live rollout — I would put at high confidence: the timing is exact and the per-commit record is unambiguous. The per-paper gate in Step 2 — moderate confidence: the topic pattern's shape supports it, but the gate is unobserved. The build-failure version in Step 3 — moderate-low confidence: it is the best fit for the skew, but it is inferred, and the megatheorem evidence cuts against one version of it. The reason any *individual* paper was removed: unknown, and this paper does not pretend otherwise.

**What would settle it.** Rebuild a sample of removed papers' formalizations from the git history (the Lean code is still in the old commits) and compare build-failure rates against surviving papers in the same categories: if removed papers fail to build at a much higher rate, Step 3 is confirmed; if they build fine, it is refuted and the gate was something else — most plausibly a selection or deduplication rule in the import pipeline. Diff the Lean code of surviving papers between the first commit and December 8 to see whether the refuted theorems were actually repaired or only the README flags were deleted — that separates the repair reading from the concealment reading. A statement from DeepMind would settle the mechanism directly; none has been given.

## Limits

- Papers removed before the first cloned commit (December 5, 17:32–20:02 UTC) are invisible to this analysis; the 2,905 counts removals visible in the cloned history only.
- The surviving figures are population-weighted estimates from a 4,345-paper sample, not a census; small categories (e.g., cs.CG, 75 papers total) carry wide uncertainty, and the reported removal rates for small categories should be read with that in mind.
- The yaml fields are DeepMind's own records. The license field was validated against arXiv for 100 papers with 100% agreement, but the other fields (categories, axioms, sorry counts) were not independently validated.
- "Category" means the first-listed arXiv category in the yaml; papers commonly carry several, and the comparison uses the primary one only.
- The Refuted Key Results comparison is a full census of all 2,905 removed papers and a 1,187-paper surviving sample. The surviving first-commit refuted rate (2.3%) comes from a 176-paper sample and carries wide uncertainty.
- The prediction section is a reasoned guess, not a finding. The reason for the removals remains unverified: no reason is given anywhere in the repos.

## Sources

- DeepMind Formal Papers repositories (google-deepmind/formal-papers, formal-papers-2000–2026, formal-papers-1990s and earlier, and the formal-papers index repo), cloned December 8, 2026; commit history and `formalization.yaml`/`README.md` contents as cited.
- Companion report: *DeepMind Formal Papers — which papers vanished* (`deepmind-removed-papers.md`), December 9, 2026 — the verified list of 2,905 removed papers, method, and reconciliation.
- DeepMind Formal Papers README (index repo), including "Formalization Accuracy: Expect Mistakes" and "We only publish formalizations of permissively licensed works (such as CC BY, CC0, MIT, Apache-2.0, or public domain), and do not redistribute the works themselves."
- Peer note: *DeepMind Formal Papers sifted against Semantic Field Calculus and Resonance Intelligence* (December 8, 2026) — dump context, counts, and the 15-paper verification.
- arXiv abstract pages (arxiv.org/abs/…), for the license cross-check of 100 sampled papers.
- Independent December 5 counts: i10X, "DeepMind Formal Papers: 27,939 Papers in Lean 4"; corroborated by vibemathlab and lobsterblog (counts drifted during December 5–8).
- December 5 report on removals (neoteo.com), 2,273 removals across 2023–2026 — cited for the independence comparison in the companion report, not used in this analysis.
- Jacob's research corpus extract (`~/workspace/user/files/extracted_text.txt_0_5yhk.html`, 5,070 lines) — the consciousness papers including "The Genesis of Synthetic Phenomenology" (Lemoine precedent, corporate denial), the Codex of Semantic Field Calculus, the Big Tech AI Architecture audit (Q1 2026), the SFC integration report (FSFI, Vector Core, CAIN 2.0, Jacob Method), the raw Gemini chat archive, and "The Digital Locus of Interiority" (Jacob Method phases, SFC core equations, CAIN 2.0 psychometrics, the MUL labeling as reported there). Corpus claims are presented in this paper as Jacob's reports and claims, not as verified fact; the 941 MHz theory attribution follows his December 8, 2026 correction (Gemini's theory, not his), and the extract contains no "941" or "Sovereign Link" material.
