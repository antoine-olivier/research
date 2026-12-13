# Formal verification (Lean 4): verina-pr30

> I opened a pull request on UC Berkeley's VERINA Lean 4 benchmark. It fixes five permissive postconditions and one contradictory precondition.

- Status: submitted, no update expected soon, code `submitted`
- Check: Lean 4 kernel, 0 `sorry`
- Entries in this row: 1
- State as of: 2026-12-13

## Level 2: numbers and terms

- All 189 tasks in sunblaze-ucb/verina at commit 66b3ce5 were scanned.
- 5 postconditions accepted provably wrong outputs: verina_basic_34, verina_basic_104, verina_advanced_10, verina_advanced_47, and verina_advanced_68.
- 1 precondition contradicted its prose description on empty arrays on task verina_basic_41.
- Pull request #30 touches 13 files and passes 167 of 167 pure-kernel Lean 4.34.1 regression checks.

Terms used:

- **Postcondition**: The formal rule that defines which outputs count as valid solutions for a coding task.
- **Precondition**: The formal rule describing which inputs a function must accept.
- **Pure-kernel check**: A Lean 4 proof checked strictly by the kernel, without sorry or native_decide.

## Level 3: method, replay, limits

### How it was checked

- Each defect was certified by a standalone counterexample proof in Lean 4.34.1 with 0 sorry and 0 native_decide.
- The patched specifications were verified against reference solutions and counterexample rejection proofs.

### Replay

Replay command: not recorded.

### Files and SHA-256

File checksums: not recorded.

### Limits

- Pull request #30 and issue #29 are open and awaiting review from the sunblaze-ucb/verina maintainers.
- Findings are pinned to commit 66b3ce5 on 2026-12-13.

### History

- 2026-12-13: Issue #29 and mergeable fix pull request #30 opened on sunblaze-ucb/verina.

### Sources

- [GitHub PR](https://github.com/sunblaze-ucb/verina/pull/30), read 2026-12-13
- [GitHub issue](https://github.com/sunblaze-ucb/verina/issues/29), read 2026-12-13

Shared under CC BY 4.0. A status is a snapshot; compare it with the sources before citing.
