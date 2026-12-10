# AI evaluation (benchmark): zerofloat-bench

> I published a benchmark of ten families of math problems. Each answer is checked by exact arithmetic, without floating-point numbers.

- Status: published, not peer reviewed, code `published-not-peer-reviewed`
- Check: two exact integer verifiers, 5,000 differential fuzz tests
- Entries in this row: 1
- State as of: 2026-12-10

## Level 2: numbers and terms

- 10 problem families, each with parameters set by a seed.
- Two exact verifiers per family. They reject 40 of 40 fake answers.
- 5000 differential fuzz tests gave 0 divergences.
- 190 of 190 reward-hacking attacks were blocked.
- Published on GitHub on 2026-12-09, commit 52ddaa35.

Terms used:

- **Zero-float verifier**: A checker that uses only integers and fractions. It has no rounding error.
- **Reward hacking**: An answer that tricks the checker instead of solving the problem.
- **Fuzz test**: A test with many random inputs.

## Level 3: method, replay, limits

### How it was checked

- The two verifiers use only the Python standard library.
- The GitHub page answered with HTTP 200 on 2026-12-09.
- The benchmark was renamed from openconstruct-10 before publication.

### Replay

Replay command: not recorded.

### Files and SHA-256

File checksums: not recorded.

### Limits

- I wrote the benchmark, the verifiers and the attacks. No independent author reviewed them.
- I did not re-run the tests for this entry.

### History

- 2026-12-09: Published on GitHub.

### Sources

- [GitHub](https://github.com/antoine-olivier/zerofloat-bench), read 2026-12-10

Shared under CC BY 4.0. A status is a snapshot; compare it with the sources before citing.
