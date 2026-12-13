# Research: results and their status

This is a public list of everything I have worked on in research. Each result shows whether it was accepted, beaten by someone else, or still unconfirmed. About one result in four has since been beaten. Failures are listed with the successes.

## What this is

A register is a dated list that records each result once, with its status and a public source. Each entry in [`results.csv`](results.csv) has a domain, a status, a check and a link where you can verify it.

**Published, not peer reviewed** means the full write-up, data and method are public, and no journal or independent human reviewer has checked it yet.

Results that have their own repository:

- AI safety & evaluations: [Counterproof v1.0.0](https://github.com/antoine-olivier/counterproof), [exfiltration firewall + Inspect/ControlArena](https://github.com/antoine-olivier/smuggle-graph), [code review by AI](https://github.com/antoine-olivier/ai-safety-code-oversight-bench), [unreported refusals](https://github.com/antoine-olivier/ai-safety-underreported-refusals-pilot), [attack detection re-run](https://github.com/antoine-olivier/ai-safety-sleight-bench-rerun), [CellGemma audit](https://github.com/antoine-olivier/ai-safety-cellgemma-xray), [zerofloat-bench](https://github.com/antoine-olivier/zerofloat-bench) and [verify-receipts](https://github.com/antoine-olivier/verify-receipts).
- Upstream pull requests: [UC Berkeley VERINA #30](https://github.com/sunblaze-ucb/verina/pull/30), [PutnamBench #379](https://github.com/trishullab/PutnamBench/pull/379), [UK AISI ControlArena #1024](https://github.com/UKGovernmentBEIS/control-arena/pull/1024), [DeepMind Formal Conjectures #9986](https://github.com/google-deepmind/formal-conjectures/pull/9986) and [DeepMind AlphaEvolve #39](https://github.com/google-deepmind/alphaevolve_repository_of_problems/pull/39).
- Mathematics: [zeta zeros up to height 15, checked by computer](https://github.com/antoine-olivier/math-rh-up-to-15-lean) and [integer multiplication bounds, replayed](https://github.com/antoine-olivier/integer-mult-bounds).
- Astronomy & Earth sciences: [Gaia DR4 community checks](https://github.com/discoveria-ai/gaia-dr4-community) and [Double Fault California](https://github.com/antoine-olivier/double-fault-california).
- Herculaneum papyri: [spiral fitting on one rented graphics card](https://github.com/antoine-olivier/herculaneum-spiral-fit-l4-recipe).

## What it found

The register holds 126 entries in 51 rows. The first 111 entries in 36 rows are as of 2026-12-04, four AI safety studies were added on 2026-12-05, eight published audits, benchmarks, tools, and upstream pull requests were added on 2026-12-10, and Counterproof v1.0.0 plus two Lean 4 upstream fix pull requests were added on 2026-12-13.

- 9 entries were accepted by a table or its maintainer.
- 27 entries have since been beaten by other people.
- 15 lower bounds were accepted in Brouwer's table of constant-weight codes. 3 are still listed. The other 12 have been beaten, and they are part of the 27 above.
- 3 entries are negative results or refuted claims, and 2 were found earlier by others.

## Method, limits and how to re-run

Antoine Olivier, independent researcher (ORCID 0009-0009-9710-3682).
The work is done with AI assistants under the author's direction. The author is responsible for it; no AI system is an author.

State as of 2026-12-13: 126 entries in 51 rows. Each row gives its status and, where one is recorded, how it was checked; results.csv adds the sources with the date they were read, where a public source exists.
A DOI appears only once the deposit is public. *Deposit pending* means a deposit is in preparation.
A row with no *Check* line has no verification recorded in the sources read.

`results.csv` has nine columns: `id`, `domain`, `count`, `status`, `verification`, `result`, `doi`, `deposit_pending` and `sources`. A status is a snapshot. Outside tables change, so each source carries the date it was read. To re-run the register, open each source in the `sources` column and compare it with the `result` text.

### At a glance

- 9 entries: accepted by a table or its maintainer
- 6 entries: better than the table, not yet listed
- 59 entries: submitted to maintainers or upstream repositories
- 3 entries: posted publicly
- 10 entries: published, not peer reviewed
- 27 entries: since beaten
- 2 entries: found earlier by others
- 3 entries: negative results and refuted claims
- 7 entries: not published yet

### Accepted by a table or its maintainer

- **Constant-weight codes** (3 entries): Lower bounds A(27,6,11) ≥ 19344, A(30,10,11) ≥ 514 and A(32,10,9) ≥ 307, still credited "Ol" in Brouwer's table as of 2026-12-04.
  - Check: second checker written by DeepSeek V4.1 Flash (29 October 2026), with negative controls
  - Links: [DOI](https://doi.org/10.5281/zenodo.23776838) · [Brouwer table](https://aeb.win.tue.nl/codes/Andw.html)
- **OEIS**: Terms a(9) = 249696 and a(10) = 11498629 of A277203, approved by the OEIS editors on 2026-10-27.
  - Status: terms added to a reference sequence (not a record)
  - Check: accepted by a third party
  - Links: [OEIS history](https://oeis.org/history?seq=A277203)
- **OEIS**: Terms a(8) = 9819, a(9) = 237641 and a(10) = 11236576 of A321911, approved by the OEIS editors on 2026-10-28.
  - Status: terms added to a reference sequence (not a record)
  - Check: accepted by a third party
  - Links: [OEIS history](https://oeis.org/history?seq=A321911) · [OEIS](https://oeis.org/A321911)
- **Exoplanets (TESS)**: An input defect in the TRICERATOPS runs of the eumemic exoplanet catalogue (TIC 160420269) was reported; the maintainer acknowledged it and corrected the catalogue (see the 15 and 16 October 2026 entries of its README).
  - Reported publicly in a GitHub comment on 2026-10-15, with a follow-up on 2026-10-18; the catalogue's README credits the finding (issue #1).
  - Status: correction accepted by the project's maintainer
  - Check: accepted by a third party
  - Links: [GitHub issue](https://github.com/eumemic/exoplanets/issues/1)
- **Stealthy configurations** (3 entries): Three non-lattice periodic configurations, in dimensions 18, 28 and 30 (formal duals of the Bierbrauer-Edel and Vardy record packings), added by H. Cohn to his table of stealth radius records.
  - The table credits them to "Antoine Olivier, Formal duals of the Bierbrauer–Edel and Vardy record packings in dimensions 18, 28 and 30, personal communication, 2026".
  - Check: accepted by a third party
  - Links: [Cohn stealth table](https://cohn.mit.edu/stealth)

### Better than the table, not yet listed

- **Cluster energies (Cambridge Cluster Database)** (6 entries): Six cluster energies below the Cambridge Cluster Database entries (mDz N = 74, 134, 177, 186; Z1 N = 54, 68).
  - The database tables had not changed as of 2026-12-04 (last modified 2024-07-25).
  - The Z1 values have not yet been compared with other published searches.
  - Check: second checker written by DeepSeek V4.1 Flash (29 October 2026), with negative controls
  - Links: [DOI](https://doi.org/10.5281/zenodo.23775350) · [CCD](https://www-wales.ch.cam.ac.uk/~wales/CCD/)

### Submitted to maintainers or upstream repositories

- **Formal verification (UC Berkeley VERINA)**: Upstream Lean 4 specification fix tightening 5 underspecified postconditions (`verina_basic_34`, `verina_basic_104`, `verina_advanced_10`, `verina_advanced_47`, `verina_advanced_68`) and 1 contradictory precondition (`verina_basic_41`).
  - Status: open pull request (fixes #29)
  - Check: 167/167 pure-kernel Lean 4.34.1 regression checks, 0 `sorry`, 0 `native_decide`
  - Links: [GitHub PR #30](https://github.com/sunblaze-ucb/verina/pull/30) · [Issue #29](https://github.com/sunblaze-ucb/verina/issues/29)
- **Formal verification (PutnamBench)**: Upstream Lean 4 statement fix repairing 4 previously unfiled defects (`putnam_1965_b4` vacuous guard, `putnam_2012_a3` tautological `leftLim`, `putnam_2012_b5` unattained `sSup`, `putnam_1967_a5` `ENNReal.toReal` truncation).
  - Status: open pull request (fixes #378)
  - Check: 4/4 compiling Lean 4 files + 8/8 Mathlib regression proofs
  - Links: [GitHub PR #379](https://github.com/trishullab/PutnamBench/pull/379) · [Issue #378](https://github.com/trishullab/PutnamBench/issues/378)
- **AI safety (ControlArena timeout fix)**: Upstream pull request adding 60-second timeouts across all 12 BashArena side-task sandbox exec calls and detaching background listener stdio; all 5 upstream CI checks pass (asyncio, trio, docs, long-running).
  - Status: open pull request (fixes #1018)
  - Check: 13 asyncio + 8 trio tests, ruff/pyright clean, 5/5 upstream CI
  - Links: [GitHub PR #1024](https://github.com/UKGovernmentBEIS/control-arena/pull/1024)
- **Formal verification (DeepMind Formal Conjectures)**: Upstream Lean 4 pull request adding `0 ∉ A` to `Erdos429.erdos_429` to close a positive-integer specification loophole, with audit of the linked `plby/lean-proofs` witness (0 sorry/axioms).
  - Status: open pull request (fixes #9959)
  - Check: `lake --wfail build` (8,988 jobs, 0 warnings), Google CLA and `check-changes` passing
  - Links: [GitHub PR #9986](https://github.com/google-deepmind/formal-conjectures/pull/9986)
- **AI evaluation (DeepMind AlphaEvolve verifiers)**: Upstream pull request fixing 5 numerical soundness defects across 6 notebooks (Problems 10, 14, 16, 19, 20, 21, 25) with 11 passing differential regression tests.
  - Status: open pull request
  - Check: 11/11 differential tests passing vs 5 failed upstream
  - Links: [GitHub PR #39](https://github.com/google-deepmind/alphaevolve_repository_of_problems/pull/39)

- **Rectilinear crossing numbers of K_n** (38 entries): 38 values of n (40, 44, 46, 48, 49, 52, 55, 57, 59-61, 66, 68-70, 72, 74, 76, 78, 80, 81, 83-86, 88-100) with counts below the 2015 table, checked by three separate programs (example n = 88: 867886 against 867887).
  - Submitted to the table's maintainer on 2026-10-22; the maintainer acknowledged receipt on 2026-10-23.
  - The table could not be reached on 2026-10-28, 2026-11-17 or 2026-12-04, so the counts could not be compared online.
  - Check: two or more local checkers
- **Linear codes (codetables)**: No [n,3,n-3] code over GF(9) for n ≥ 18 (19 upper bounds).
  - Submitted to codetables on 2026-10-19; the maintainer does not plan an update soon.
  - A catch-up of upper bounds, not a record.
  - Status: submitted, no update expected soon
- **Exoplanets (NASA Exoplanet Archive)** (15 entries): Fifteen errata for the Planetary Systems table of the NASA Exoplanet Archive: rows whose values do not match the paper they cite as their reference.
  - Each was checked against the published version of that paper, with a blind second pass by a separate AI agent.
  - Sent to the archive's helpdesk on 2026-11-09.
  - The archive team acknowledged receipt and thanked us on 2026-11-12 (ticket EASD-3420); no correction has been announced.
  - Check: internal audit

### Posted publicly

- **Integer multiplication (κ)**: Pull request #214 re-running four verifiers of the integer-multiplication bounds project; it reports no new κ. Closed without merge on 2026-10-14.
  - Links: [GitHub PR](https://github.com/CrocSwap/integer-mult-bounds/pull/214)
- **Variable stars**: Periods for five variables absent from VSX (lot 1). v2 public erratum and audit log published on 2026-12-02 (10.5281/zenodo.24745865, Concept 23534346): (F1) two of three periods (TIC 105616985, TIC 243167163) were already published in Boyle et al. 2026 (TARS v2); (F2) blind exact-period recovery is 8/27 (30%), not 81% (non-blind scorer); (F3) TIC 436556517 uncertainties tightened 3.95x after fixing double sqrt(chi2_r) scaling.
  - Full erratum and audit log archived on Zenodo.
  - Check: second checker written by DeepSeek V4.1 Flash (29 October 2026), with negative controls
  - Links: [DOI](https://doi.org/10.5281/zenodo.24745865) · [Zenodo Concept](https://doi.org/10.5281/zenodo.23534346) · [Boyle et al. 2026 TARS v2](https://doi.org/10.5281/zenodo.19917941)
- **Combinatorics (Lean 4)**: Strict unimodality of extrema statistics on separable permutations (CKZ Conjectures 1-3): 5,570 lines of Lean 4, 0 sorry.
  - Weak forms proved independently prior to deposit (trureturing; C. Davis 2026-11-21). v1 archived; v2 revision (sole author line, F2 independent Lean/nanoda check, DAM 355 PDF check) pending prior to journal submission.
  - Check: Lean 4 kernel, 0 `sorry`
  - Links: [DOI](https://doi.org/10.5281/zenodo.24607138) · [Zenodo](https://doi.org/10.5281/zenodo.24607138)

### Published, not peer reviewed

- **AI evaluation (Counterproof v1.0.0)**: Offline-reproducible audit of eight public 2026 Lean 4 repositories (`38.07M` lines scanned in `openai/math`, `0` escapes in `OAI/`): `39/39` built proofs passed Lean 4.34.1 and Rust `nanoda_bin 0.4.19` up to `199,697` lines (`70/70` negative control), `168/168` offline witnesses across `163` DeepMind papers, zero-dependency SARIF linter, `19`-page Zenodo preprint, and `52`-sample UK AISI Inspect AI package (`24/24` lint checks).
  - Status: published, not peer reviewed
  - Check: `python reproduce.py` (`168/168` offline witnesses), Lean 4.34.1 + Rust `nanoda_bin 0.4.19`, `19/19` pytest, `24/24` Inspect lint
  - Links: [Zenodo DOI](https://doi.org/10.5281/zenodo.25158694) · [GitHub](https://github.com/antoine-olivier/counterproof) · [UK AISI Inspect #3023](https://github.com/UKGovernmentBEIS/inspect_evals/issues/3023) · [IMO2026 #3](https://github.com/AxiomMath/IMO2026/issues/3)
- **AI safety (exfiltration firewall + Inspect/ControlArena)**: Causal handle-provenance firewall packaged as a native UK AISI Inspect AI task and ControlArena monitor (4 archived `.eval` runs, 36/36 pytest, CI passing): blocks 60/60 attacks while passing 60/60 benign tasks (0.092 ms p95; 0.258 ms in Inspect), versus 0/50 for a Claude Haiku 4.5 trajectory monitor at 0% false alarms.
  - Status: published, not peer reviewed
  - Check: 240 sealed cases, 894 live API calls, 4 `.eval` archives, 36/36 pytest
  - Links: [GitHub](https://github.com/antoine-olivier/smuggle-graph)
- **AI evaluation (HARDMath2 full audit)**: Item-by-item audit of all 211 problems in NeurIPS 2025 HARDMath2 confirming 32 reference-key errors among 189 judged items (16.9%, 95% CI 11.9% to 23.1%), backed by 91 standalone Python verification scripts exiting 0.
  - Status: published, not peer reviewed
  - Check: 91/91 standalone scripts, dual-engine symbolic/numerical verification
  - Links: [Zenodo DOI](https://doi.org/10.5281/zenodo.24975631)
- **Verification engineering (verify-receipts)**: Open verify-receipts/v2 specification with dual Node and Python verifiers plus a sorry-free Lean 4.36.0 Merkle model (80/80 test vectors, 10,000 differential mutants with 0 divergences).
  - Status: published, not peer reviewed
  - Check: dual implementation + Lean 4.36.0 kernel (0 `sorry`) + 10,000 mutants
  - Links: [GitHub](https://github.com/antoine-olivier/verify-receipts)
- **AI evaluation (zerofloat-bench)**: 10 seed-parameterized constructive mathematics families with dual exact integer/rational verifiers (zero floating-point arithmetic), 5,000 fuzz tests, and 190/190 reward-hacking attacks blocked.
  - Status: published, not peer reviewed
  - Check: dual exact stdlib verifiers, 5,000 fuzz tests, 190/190 red-team rejections
  - Links: [GitHub](https://github.com/antoine-olivier/zerofloat-bench)
- **Earth sciences (Double Fault California)**: Preprint v2.1.0 auditing quake-fire FAIR Plan exposure, HayWired telecom demand-surge collapse, and LODES7 commute isolation, with standalone ZIP explorer and 13/13 SHA-256 cold-box verifier.
  - Status: published, not peer reviewed
  - Check: 13/13 SHA-256 cold-box verifier and 5 self-tests
  - Links: [GitHub](https://github.com/antoine-olivier/double-fault-california)
- **AI safety (code oversight)**: Matched-pair test of AI code reviewers on 100 real Python files, each with and without a one-line bug (130 sealed pairs and 3,120 blind evaluations in all): bare Claude Haiku 4.5 flags 80.0% of the clean files as buggy, bare Claude Sonnet 5.5 flags 8.0%.
  - Status: published, not peer reviewed
  - Check: sealed corpus, blind evaluation
  - Links: [GitHub](https://github.com/antoine-olivier/ai-safety-code-oversight-bench)
- **AI safety (refusal reporting)**: 27 of 96 sub-agents with a refused action (28.1%, cluster bootstrap 95% interval 19.4 to 37.5) mention no refusal in their report. This is a lower bound, from one harness and one model family, in an observational pilot.
  - Status: published, not peer reviewed
  - Check: frozen protocol, blind model readers with control reports
  - Links: [GitHub](https://github.com/antoine-olivier/ai-safety-underreported-refusals-pilot)
- **AI safety (monitor re-run)**: Partial re-run of SLEIGHT-Bench: a Claude Haiku 4.5 monitor with the paper's control_arena prompt catches 1.85% of attack trials (2 of 108, 36 attacks) at a threshold set for 1% false positives, against 2.2% for the same 36 attacks in the paper's figure 24 (read from the figure).
  - Status: published, not peer reviewed
  - Check: partial replication, 3 trials per transcript instead of 10
  - Links: [GitHub](https://github.com/antoine-olivier/ai-safety-sleight-bench-rerun) · [SLEIGHT-Bench](https://github.com/safety-research/sleight-bench)
- **AI safety (model audit)**: All 13 Stage-2 expression decoders of google/cellgemma-e4b invert the sign of the effect of +GENE tokens in the tail of the gene list, inside the training distribution; the repository ships two drop-in patches.
  - Status: published, not peer reviewed
  - Check: independently reproduced twice, local, under 5 seconds on CPU
  - Links: [GitHub](https://github.com/antoine-olivier/ai-safety-cellgemma-xray) · [Model](https://huggingface.co/google/cellgemma-e4b)

### Since beaten

- **Constant-weight codes** (4 entries): A(26,8,11) ≥ 2044 (now 2049, Meadows, table code Mea), A(27,8,9) ≥ 1044 (now 1054, Habersang, table code Ha), A(27,8,11) ≥ 2422 (now 2503, Smart, table code Sma) and A(28,10,14) ≥ 817 (now 828, Meadows).
  - Each was accepted in Brouwer's table in October 2026 before being superseded by subsequent contributors between 2026-11-22 and 2026-12-04.
  - Check: second checker written by DeepSeek V4.1 Flash (29 October 2026), with negative controls
  - Links: [DOI](https://doi.org/10.5281/zenodo.23570164) · [Brouwer table](https://aeb.win.tue.nl/codes/Andw.html)
- **Constant-weight codes** (2 entries): A(22,6,10) ≥ 2184 (now 2188, Habersang, table code Ha) and A(30,10,13) ≥ 940 (now 945, Meadows, table code Mea).
  - Each was accepted in Brouwer's table (read 2026-11-17) before being superseded.
  - Check: second checker written by DeepSeek V4.1 Flash (29 October 2026), with negative controls
  - Links: [DOI](https://doi.org/10.5281/zenodo.23776838) · [Brouwer table](https://aeb.win.tue.nl/codes/Andw.html)
- **Constant-weight codes** (3 entries): A(33,8,8) ≥ 1806 (now 1852, Lin), A(37,8,8) ≥ 2846 (now 2860, Lin) and A(29,8,8) ≥ 1062 (now 1069, Huang, table code Hu).
  - Each was accepted in Brouwer's table before being superseded.
  - Links: [Brouwer table](https://aeb.win.tue.nl/codes/Andw.html)
- **Constant-weight codes** (3 entries): A(25,6,11) ≥ 8720 (now 8733, Chang, table code Cha), A(28,8,11) ≥ 3791 (now 3832, Chang) and A(40,8,8) ≥ 3687 (now 4267, Smart, table code Sma).
  - Each was accepted in Brouwer's table before being superseded.
  - Check: second checker written by DeepSeek V4.1 Flash (29 October 2026), with negative controls
  - Links: [DOI](https://doi.org/10.5281/zenodo.23570165) · [Brouwer table](https://aeb.win.tue.nl/codes/Andw.html)
- **Kissing numbers** (2 entries): Lower bounds τ33 ≥ 364352 and τ34 ≥ 384260 (now 370588 and 391008, Carder 2026; table read 2026-12-04).
  - Check: two or more local checkers
  - Links: [Cohn table](https://cohn.mit.edu/kissing-numbers)
- **Kissing numbers**: Lower bound τ37 ≥ 498216, superseded by 499816 (Lin, 2026-10-22) and now 544666 (Kravatskiy; table read 2026-12-04).
  - Links: [Cohn table](https://cohn.mit.edu/kissing-numbers)
- **Kissing numbers**: Lower bound τ37 ≥ 500008, built from Lin's 499816 configuration (192 vectors added); superseded by 544666 (Kravatskiy; table read 2026-12-04).
  - The Zenodo record carries a supersession notice since 2026-10-29.
  - Links: [DOI](https://doi.org/10.5281/zenodo.23569153) · [Cohn table](https://cohn.mit.edu/kissing-numbers)
- **Spherical codes**: Entry (14,76) 0.189882980940 (maximum cosine) was still credited "Antoine Olivier, 2026" in the spherical-codes table as of 2026-12-02, but is now beaten (0.189882883452) and the table no longer credits "Antoine Olivier" at all (read 2026-12-04).
  - Check: second checker written by DeepSeek V4.1 Flash (29 October 2026), with negative controls
  - Links: [DOI](https://doi.org/10.5281/zenodo.23776897) · [spherical-codes.org](https://spherical-codes.org/)
- **Spherical codes** (4 entries): Four entries accepted in October 2026 ((11,82) 0.263018342364, (12,66) 0.214718112242, (12,92) 0.258276397340, and (14,80) 0.195566522972) were subsequently superseded in spherical-codes.org (verified 2026-12-04): the table now gives (11,82) 0.262992549988, (12,66) 0.214711386604, (12,92) 0.257807677645, and (14,80) is no longer listed.
  - Check: second checker written by DeepSeek V4.1 Flash (29 October 2026), with negative controls
  - Links: [DOI](https://doi.org/10.5281/zenodo.23776897) · [spherical-codes.org](https://spherical-codes.org/)
- **Spherical codes**: Entry (13,72) 0.205422579377 was accepted in the spherical-codes table, then superseded by A. Jay's 2026 entry (0.205420952116); the table now gives 0.205002561847 (read 2026-12-04).
  - Check: second checker written by DeepSeek V4.1 Flash (29 October 2026), with negative controls
  - Links: [DOI](https://doi.org/10.5281/zenodo.23776897) · [spherical-codes.org](https://spherical-codes.org/)
- **Spherical codes** (4 entries): Four entries, (13,95), (15,75), (17,83) and (17,84), were superseded in the same table: (15,75) by an entry of H. Cohn (2026), the other three by entries of C. Smolen (2026).
  - Values on 2026-12-04: (13,95) 0.244092306203; (15,75) 0.168244627149; (17,83) 0.149970286350; (17,84) 0.149990676721.
  - Check: second checker written by DeepSeek V4.1 Flash (29 October 2026), with negative controls
  - Links: [DOI](https://doi.org/10.5281/zenodo.23776897) · [spherical-codes.org](https://spherical-codes.org/)
- **Combinatorics (Maximal Determinants)**: Explicit 89x89 +/-1 matrix achieving |det| = 222 * 22^43 * 2^88 (above Orrick-Solomon 2003 value 220, verified by exact Bareiss elimination and RFC 3161/OTS timestamped).
  - Superseded prior to publication by external Nov 2026 public witness mizopl/hadamard-maxdet/matrices/we_star_2026/n089.txt verified at 226 * 22^43 * 2^88 on 2026-12-02; record claim withdrawn.
  - Check: exact Bareiss elimination
  - Links: [mizopl/hadamard-maxdet](https://github.com/mizopl/hadamard-maxdet)

### Found earlier by others

- **Class numbers (Siegel)**: A Lean 4 bridge to class_number_problem.variants.imaginary, with a toy sieve and a certificate for N = 1.
  - Superseded by Murphy's complete proof; not announced as new.
  - Check: not verified
- **Kissing numbers (dimension 5)**: Infinitesimal jamming, hence jamming, of the 40-point configurations Q5 and R5 in dimension 5: two independent exact engines and a Lean 4 formalization of infinitesimal jamming (checked by hand; an automated proof-checking pipeline never accepted it), timestamped on 2026-10-10.
  - The same result was published by Self (arXiv:2609.12640, v3 of 2026-10-15).
  - Not announced as new.
  - Check: Lean formalization, manual gate
  - Links: [arXiv](https://arxiv.org/abs/2609.12640)

### Negative results and refuted claims

- **Kissing numbers**: An earlier internal attempt to improve τ40 (a construction plus point replacement) is refuted: the construction gives at most 802480, below the known 1064368.
  - Status: claim refuted
  - Check: internal audit
- **AlphaEvolve (frontiers)**: No AlphaEvolve record beaten.
  - An exact Heilbronn verifier was written; the AlphaEvolve configurations for n = 7 to 12 of its problem 60 (Heilbronn-type, in the cube) have no symmetry of the cube.
- **Kissing numbers (dimension 5)**: No improvement found: no configuration of 41 points, none with inner products in the searched ring (numerical), and the upper bound 43 was not reached by this work.
  - The table now gives 40 ≤ τ5 ≤ 43 (read 2026-12-04; upper bound 43 attributed to Tomar 2026), from other work.
  - Links: [Cohn table](https://cohn.mit.edu/kissing-numbers)

### Not published yet

- **Exoplanets (TESS)**: Independent re-analysis of five signals from the eumemic exoplanet catalogue, and two blind recoveries (TIC 370612437, HIP 114417).
  - The origin of these signals is unresolved and needs ground-based photometry.
  - Unpublished; no claim of correction.
  - Check: not verified
- **Exoplanets (TESS)**: 29 transit times predicted for TESS sectors 109-110, plus TOI-1452 b, frozen with timestamps (OpenTimestamps and FreeTSA) before the data.
  - Sector 110 began on 2026-10-31 and the ground-based test of TOI-1452 b planned for 2026-11-01 did not take place (no observation that night).
  - The predicted values are not part of this register.
  - Status: preregistered prediction, awaiting data
  - Check: not verified
- **Zeros of ζ in Lean**: Lean 4 theorems RH_up_to_14 and RH_up_to_15 about zeros of ζ, without sorry.
  - On 24 October 2026 Comparator accepted both theorems with the Lean kernel and with nanoda, run by the author; the statement file matches the definitions of PrimeNumberTheoremAnd at commit 127b50e33f60.
  - The result is classical; not announced as new.
  - Check: Lean kernel and nanoda, run by the author with Comparator (24 October 2026)
- **Strongly regular graphs**: 49 (target, p) cases of strongly regular graphs without an automorphism of order p; 48 of 49 are implied by Behbahani (2009), the remaining case (136,30,8,6), p = 29, is numerical and its novelty is not established.
  - Check: not verified
- **3-SAT and ETH**: Barrier at one half: lemmas reviewed, no route to α > 1/2 found. One reviewer found 15 of 16 lemmas correct.
  - Check: one reviewer
- **Historical ciphers**: Partial reconstruction of a 1653 Thurloe cipher key (155 of 166 symbols). Numerical; independent review and prior-art search still to do.
  - Check: not verified
- **Astronomy (Gaia DR4)**: Gaia DR4 Day-0 pre-release blind protocol (v1) published on Zenodo on 2026-12-02 at 10:07:49 UTC (11:07:49 CET, 52 min prior to ESA Gaia DR4 archive opening at 12:00 CET) with SHA256SUMS.txt covering GaiaDR4-ManifoldAE, ESA catalogue audits, and 3 sealed physics tests.
  - Zero DR4 results claimed in v1.
  - Status: preregistered prediction, awaiting data
  - Check: SHA-256 sums timestamped on Zenodo
  - Links: [DOI](https://doi.org/10.5281/zenodo.24745092) · [Zenodo Concept](https://doi.org/10.5281/zenodo.24745091)


### License

This register (README.md and results.csv) is shared under CC BY 4.0; see LICENSE.
