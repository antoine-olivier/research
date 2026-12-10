# Verification engineering: verify-receipts-v2

> I published an open specification called verify-receipts v2, two matching programs, and a Lean proof of its Merkle model.

- Status: published, not peer reviewed, code `published-not-peer-reviewed`
- Check: two implementations, Lean 4 proof, 10,000 differential mutants
- Entries in this row: 1
- State as of: 2026-12-10

## Level 2: numbers and terms

- Two implementations, one in Node and one in Python. They agree on 80 of 80 test vectors.
- 10000 differential mutants gave 0 divergences.
- The Lean 4.36.0 kernel verified 10 of 10 theorems, with 0 sorry.
- Published on GitHub on 2026-12-09, with commit dd9465e6.

Terms used:

- **Lean 4**: A proof assistant. A proof with 0 sorry has no gap that the checker was told to skip.
- **Differential mutants**: Altered inputs used to see whether the two programs ever disagree.
- **Merkle model**: A tree of fingerprints that proves what a set of data contains.

## Level 3: method, replay, limits

### How it was checked

- The two programs were compared on the same vectors and mutants.
- The Lean kernel checked the Merkle model.
- The GitHub page answered with HTTP 200 on 2026-12-09.

### Replay

Replay command: not recorded.

### Files and SHA-256

File checksums: not recorded.

### Limits

- I wrote the specification, the programs and the proof. No independent author reviewed them.
- I did not re-run the tests for this entry.

### History

- 2026-12-09: Published on GitHub.

### Sources

- [GitHub](https://github.com/antoine-olivier/verify-receipts), read 2026-12-10

Shared under CC BY 4.0. A status is a snapshot; compare it with the sources before citing.
