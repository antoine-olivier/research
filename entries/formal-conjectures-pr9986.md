# Formal verification (Lean 4): formal-conjectures-pr9986

> I fixed a specification error in Google DeepMind's formal conjectures repository. My pull request builds cleanly and is open.

- Status: submitted, no update expected soon, code `submitted`
- Check: strict Lean build, warnings as errors, 8,988 jobs
- Entries in this row: 1
- State as of: 2026-12-10

## Level 2: numbers and terms

- Pull request 9986, which fixes issue 9959.
- I added the condition that 0 is not in A, in problem file 429. This closes a trivial loophole for n at most 1.
- The linked external proof has 0 sorry and no extra axioms.
- The strict build ran 8988 jobs with 0 warnings.
- The Google CLA and the change check both pass.
- Opened on 2026-12-09, commit c4ad2754. Checks read on 2026-12-10.

Terms used:

- **Lean 4**: A proof assistant. A proof with 0 sorry has no gap that the checker was told to skip.
- **Pull request**: A proposed change to another person's code repository.
- **Specification**: The Lean statement that says what a conjecture claims.

## Level 3: method, replay, limits

### How it was checked

- I built the project with the strict flag that turns warnings into errors.
- I read the proof of the linked result for gaps.

### Replay

Replay command: not recorded.

### Files and SHA-256

File checksums: not recorded.

### Limits

- The pull request is open. The maintainers have not merged it.
- Passing checks do not mean that the maintainers accept the change.

### History

- 2026-12-09: Pull request opened.
- 2026-12-10: CLA and change checks read as passing.

### Sources

- [GitHub PR](https://github.com/google-deepmind/formal-conjectures/pull/9986), read 2026-12-10

Shared under CC BY 4.0. A status is a snapshot; compare it with the sources before citing.
