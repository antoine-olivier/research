# Formal verification (Lean 4): putnambench-pr379

> I submitted a pull request to PutnamBench fixing four unfiled Lean 4 statement bugs where trivial functions or library defaults broke the intended math problem.

- Status: submitted, no update expected soon, code `submitted`
- Check: Lean 4 kernel, 0 `sorry`
- Entries in this row: 1
- State as of: 2026-12-13

## Level 2: numbers and terms

- All 672 Lean 4 files in trishullab/PutnamBench (commit 5fb50bb) were scanned.
- 4 previously unfiled statement bugs were certified: putnam_1965_b4, putnam_2012_a3, putnam_2012_b5, and putnam_1967_a5.
- Pull request #379 edits 4 files and passes 4 of 4 file builds plus 8 of 8 Mathlib regression proofs.

Terms used:

- **Vacuous guard**: An implication whose condition can be made false by a trivial input, making the theorem trivially true.
- **Total function**: A library function defined on every input, even when a mathematical limit does not exist.

## Level 3: method, replay, limits

### How it was checked

- Each bug was certified by a standalone Lean 4.34.1 witness with 0 sorry and 0 native_decide.
- All four patched statements were compiled against Mathlib with regression proofs checking both intended solutions and rejected cheats.

### Replay

Replay command: not recorded.

### Files and SHA-256

File checksums: not recorded.

### Limits

- Pull request #379 and issue #378 are open and awaiting review from the PutnamBench maintainers.
- Findings are pinned to commit 5fb50bb on 2026-12-13.

### History

- 2026-12-13: Issue #378 and mergeable fix pull request #379 opened on trishullab/PutnamBench.

### Sources

- [GitHub PR](https://github.com/trishullab/PutnamBench/pull/379), read 2026-12-13
- [GitHub issue](https://github.com/trishullab/PutnamBench/issues/378), read 2026-12-13

Shared under CC BY 4.0. A status is a snapshot; compare it with the sources before citing.
