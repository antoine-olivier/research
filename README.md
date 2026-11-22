# Research results register

Antoine Olivier, independent researcher (ORCID 0009-0009-9710-3682).
The work is done with AI assistants under the author's direction. The author is responsible for it; no AI system is an author.

State as of 2026-11-22: 108 entries in 32 rows. Each row gives its status and, where one is recorded, how it was checked; results.csv adds the sources with the date they were read, where a public source exists.
A DOI appears only once the deposit is public. *Deposit pending* means a deposit is in preparation.
A row with no *Check* line has no verification recorded in the sources read.

## At a glance

- 18 entries: accepted by a table or its maintainer
- 6 entries: better than the table, not yet listed
- 54 entries: submitted to the table maintainers
- 2 entries: posted publicly
- 17 entries: since beaten
- 2 entries: found earlier by others
- 3 entries: negative results and refuted claims
- 6 entries: not published yet

## Accepted by a table or its maintainer

- **Constant-weight codes**: Lower bound A(27,8,11) ≥ 2422, accepted in Brouwer's table of constant-weight codes (credit "Ol").
  - Check: second checker written by DeepSeek V4.1 Flash (29 October 2026), with negative controls
  - Links: [DOI](https://doi.org/10.5281/zenodo.23570165) · [Brouwer table](https://aeb.win.tue.nl/codes/Andw.html)
- **Constant-weight codes** (6 entries): Lower bounds A(27,6,11) ≥ 19344, A(26,8,11) ≥ 2044, A(27,8,9) ≥ 1044, A(28,10,14) ≥ 817, A(30,10,11) ≥ 514 and A(32,10,9) ≥ 307, accepted in Brouwer's table.
  - Check: second checker written by DeepSeek V4.1 Flash (29 October 2026), with negative controls
  - Links: [DOI](https://doi.org/10.5281/zenodo.23776838) · [Brouwer table](https://aeb.win.tue.nl/codes/Andw.html)
- **Spherical codes** (5 entries): Five entries of the spherical-codes table, credited "Antoine Olivier, 2026": (11,82) 0.263018342364; (12,66) 0.214718112242; (12,92) 0.258276397340; (14,76) 0.189882980940; (14,80) 0.195566522972 (maximum cosine).
  - Check: second checker written by DeepSeek V4.1 Flash (29 October 2026), with negative controls
  - Links: [DOI](https://doi.org/10.5281/zenodo.23776897) · [spherical-codes.org](https://spherical-codes.org/)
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

## Better than the table, not yet listed

- **Cluster energies (Cambridge Cluster Database)** (6 entries): Six cluster energies below the Cambridge Cluster Database entries (mDz N = 74, 134, 177, 186; Z1 N = 54, 68).
  - The database tables had not changed as of 2026-11-17 (last modified 2024-07-25).
  - The Z1 values have not yet been compared with other published searches.
  - Check: second checker written by DeepSeek V4.1 Flash (29 October 2026), with negative controls
  - Links: [DOI](https://doi.org/10.5281/zenodo.23775350) · [CCD](https://www-wales.ch.cam.ac.uk/~wales/CCD/)

## Submitted to the table maintainers

- **Rectilinear crossing numbers of K_n** (38 entries): 38 values of n (40, 44, 46, 48, 49, 52, 55, 57, 59-61, 66, 68-70, 72, 74, 76, 78, 80, 81, 83-86, 88-100) with counts below the 2015 table, checked by three separate programs (example n = 88: 867886 against 867887).
  - Submitted to the table's maintainer on 2026-10-22; the maintainer acknowledged receipt on 2026-10-23.
  - The table could not be reached on 2026-10-28 or on 2026-11-17, so the counts could not be compared online.
  - Check: two or more local checkers
- **Linear codes (codetables)**: No [n,3,n-3] code over GF(9) for n ≥ 18 (19 upper bounds).
  - Submitted to codetables on 2026-10-19; the maintainer does not plan an update soon.
  - A catch-up of upper bounds, not a record.
  - Status: submitted, no update expected soon
- **Exoplanets (NASA Exoplanet Archive)** (15 entries): Fifteen errata for the Planetary Systems table of the NASA Exoplanet Archive: rows whose values do not match the paper they cite as their reference.
  - Each was checked against the published version of that paper, with a blind second pass by a separate AI agent.
  - Sent to the archive's helpdesk on 2026-11-09; no reply is recorded.
  - Status: submitted, no answer
  - Check: internal audit

## Posted publicly

- **Integer multiplication (κ)**: Pull request #214 re-running four verifiers of the integer-multiplication bounds project; it reports no new κ. Closed without merge on 2026-10-14.
  - Links: [GitHub PR](https://github.com/CrocSwap/integer-mult-bounds/pull/214)
- **Variable stars**: Periods for five variables absent from VSX (lot 1).
  - Three have no catalogued period or type (TIC 105616985, 243167163, 243167066; flagged variable from Gaia scatter by Maíz Apellániz et al. 2023; automated Green et al. 2023 ellipsoidal fit for TIC 243167066 (orbital period 4.385399 d, i.e. 2.193 d, slightly outside the adopted 2.30 ± 0.09 d (below its lower bound, 2.21 d))).
  - Two were reported before: TIC 436556517 (0.44 d, Thiemann et al. 2021; automated fit at 2.2007 d, Green et al. 2023) and TIC 402964191 (scored by Green et al. 2023).
  - Green et al. kept none of these three stars as an ellipsoidal candidate.
  - A note for RNAAS is in preparation.
  - Check: second checker written by DeepSeek V4.1 Flash (29 October 2026), with negative controls
  - Links: [DOI](https://doi.org/10.5281/zenodo.23534347) · [VSX](https://vsx.aavso.org/) · [Green et al. 2023 (MNRAS 522, 29; table read on VizieR J/MNRAS/522/29)](https://doi.org/10.1093/mnras/stad915)

## Since beaten

- **Constant-weight codes** (2 entries): A(22,6,10) ≥ 2184 (now 2186, Milshtein, table code Mi) and A(30,10,13) ≥ 940 (now 941, Boisclair, table code Bo).
  - Each was accepted in Brouwer's table (read 2026-11-17) before being superseded.
  - Check: second checker written by DeepSeek V4.1 Flash (29 October 2026), with negative controls
  - Links: [DOI](https://doi.org/10.5281/zenodo.23776838) · [Brouwer table](https://aeb.win.tue.nl/codes/Andw.html)
- **Constant-weight codes** (3 entries): A(33,8,8) ≥ 1806 (now 1852, Lin), A(37,8,8) ≥ 2846 (now 2860, Lin) and A(29,8,8) ≥ 1062 (now 1068, Boisclair, table code Bo).
  - Each was accepted in Brouwer's table before being superseded.
  - Links: [Brouwer table](https://aeb.win.tue.nl/codes/Andw.html)
- **Constant-weight codes** (3 entries): A(25,6,11) ≥ 8720 (now 8733, Chang, table code Cha), A(28,8,11) ≥ 3791 (now 3832, Chang) and A(40,8,8) ≥ 3687 (now 3752, Wu).
  - Each was accepted in Brouwer's table before being superseded.
  - Check: second checker written by DeepSeek V4.1 Flash (29 October 2026), with negative controls
  - Links: [DOI](https://doi.org/10.5281/zenodo.23570165) · [Brouwer table](https://aeb.win.tue.nl/codes/Andw.html)
- **Kissing numbers** (2 entries): Lower bounds τ33 ≥ 364352 and τ34 ≥ 384260 (now 370408 and 390992, Kravatskiy 2026; table read 2026-11-17).
  - Check: two or more local checkers
  - Links: [Cohn table](https://cohn.mit.edu/kissing-numbers)
- **Kissing numbers**: Lower bound τ37 ≥ 498216, superseded by 499816 (Lin, 2026-10-22) and now 505638 (Kravatskiy; table read 2026-11-17).
  - Links: [Cohn table](https://cohn.mit.edu/kissing-numbers)
- **Kissing numbers**: Lower bound τ37 ≥ 500008, built from Lin's 499816 configuration (192 vectors added); superseded by 505638 (Kravatskiy; table read 2026-11-17).
  - The Zenodo record carries a supersession notice since 2026-10-29.
  - Links: [DOI](https://doi.org/10.5281/zenodo.23569153) · [Cohn table](https://cohn.mit.edu/kissing-numbers)
- **Spherical codes**: Entry (13,72) 0.205422579377 was accepted in the spherical-codes table, then superseded by A. Jay's 2026 entry (0.205420952116).
  - Check: second checker written by DeepSeek V4.1 Flash (29 October 2026), with negative controls
  - Links: [DOI](https://doi.org/10.5281/zenodo.23776897) · [spherical-codes.org](https://spherical-codes.org/)
- **Spherical codes** (4 entries): Four entries, (13,95), (15,75), (17,83) and (17,84), were superseded in the same table: (15,75) by an entry of H. Cohn (2026), the other three by entries of C. Smolen (2026).
  - Check: second checker written by DeepSeek V4.1 Flash (29 October 2026), with negative controls
  - Links: [DOI](https://doi.org/10.5281/zenodo.23776897) · [spherical-codes.org](https://spherical-codes.org/)

## Found earlier by others

- **Class numbers (Siegel)**: A Lean 4 bridge to class_number_problem.variants.imaginary, with a toy sieve and a certificate for N = 1.
  - Superseded by Murphy's complete proof; not announced as new.
  - Check: not verified
- **Kissing numbers (dimension 5)**: Infinitesimal jamming, hence jamming, of the 40-point configurations Q5 and R5 in dimension 5: two independent exact engines and a Lean 4 formalization of infinitesimal jamming (checked by hand; an automated proof-checking pipeline never accepted it), timestamped on 2026-10-10.
  - The same result was published by Self (arXiv:2609.12640, v3 of 2026-10-15).
  - Not announced as new.
  - Check: Lean formalization, manual gate
  - Links: [arXiv](https://arxiv.org/abs/2609.12640)

## Negative results and refuted claims

- **Kissing numbers**: An earlier internal attempt to improve τ40 (a construction plus point replacement) is refuted: the construction gives at most 802480, below the known 1064368.
  - Status: claim refuted
  - Check: internal audit
- **AlphaEvolve (frontiers)**: No AlphaEvolve record beaten.
  - An exact Heilbronn verifier was written; the AlphaEvolve configurations for n = 7 to 12 of its problem 60 (Heilbronn-type, in the cube) have no symmetry of the cube.
- **Kissing numbers (dimension 5)**: No improvement found: no configuration of 41 points, none with inner products in the searched ring (numerical), and the upper bound 43 was not reached by this work.
  - The table now gives 40 ≤ τ5 ≤ 43 (read 2026-11-17), from other work.
  - Links: [Cohn table](https://cohn.mit.edu/kissing-numbers)

## Not published yet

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

## License

This register (README.md and results.csv) is shared under CC BY 4.0; see LICENSE.
