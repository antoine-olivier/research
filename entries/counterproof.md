# AI evaluation (benchmark audit): counterproof

> I audited eight public 2026 Lean 4 AI repositories. Every locally compiled proof passed two independent proof checkers, while statement bugs surfaced in public benchmarks.

- Status: published, not peer reviewed, code `published-not-peer-reviewed`
- Check: two or more local checkers
- Entries in this row: 1
- State as of: 2026-12-13
- DOI: [10.5281/zenodo.25158694](https://doi.org/10.5281/zenodo.25158694)

## Level 2: numbers and terms

- Eight public 2026 Lean 4 repositories were audited across seven audit units.
- 211,642 Lean files totaling 38.07 million lines were scanned in openai/math, with 0 kernel escapes inside OAI/.
- 39 of 39 built openai/math challenges passed both Lean 4.34.1 and Rust nanoda_bin 0.4.19 up to 199,697 lines. A negative control verified 70 of 70 export mutants.
- 168 of 168 offline witnesses replayed across 163 DeepMind papers in roughly 70 seconds.
- A 52-sample UK AISI Inspect AI package passed 19 of 19 tests and 24 of 24 official lint checks under issue #3023.

Terms used:

- **Proof kernel**: The small core program that checks every logical step of a formal proof.
- **Statement fidelity**: Whether the coded Lean 4 statement matches the actual problem advertised in prose.
- **NanoDa**: An independent proof checker written in Rust that re-verifies exported Lean 4 proofs.

## Level 3: method, replay, limits

### How it was checked

- Mechanical proof checks ran locally under Lean 4.34.1 and Rust nanoda_bin 0.4.19, verified with 70 deterministic export mutants.
- Offline witnesses and the zero-dependency SARIF linter replay via one offline command: python reproduce.py.
- Broader semantic statement labels used cross-family blind model audits and are kept separate from mechanical proofs.

### Replay

Replay command: not recorded.

### Files and SHA-256

File checksums: not recorded.

### Limits

- This is a technical preprint on Zenodo, DOI 10.5281/zenodo.25158694, not a peer reviewed journal article.
- Live dual-kernel replay covers 39 of 456 selected openai/math targets; 417 targets stayed on static and statement checks.
- Semantic scope counts come from cross-family model agreement rather than an independent human gold set.

### History

- 2026-12-13: Release v1.0.0 tagged on GitHub, 19-page preprint published on Zenodo, and Inspect AI package submitted as issue #3023.

### Sources

- [Zenodo](https://doi.org/10.5281/zenodo.25158694), read 2026-12-13
- [GitHub](https://github.com/antoine-olivier/counterproof), read 2026-12-13
- [UK AISI Inspect issue #3023](https://github.com/UKGovernmentBEIS/inspect_evals/issues/3023), read 2026-12-13

Shared under CC BY 4.0. A status is a snapshot; compare it with the sources before citing.
