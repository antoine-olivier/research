# AI safety (code oversight): ai-safety-code-oversight

> I tested AI code reviewers on 100 real Python files, each with and without a one-line bug. Bare Claude Haiku 4.5 wrongly flags 80 percent of the clean files.

- Status: published, not peer reviewed, code `published-not-peer-reviewed`
- Check: sealed corpus, blind evaluation
- Entries in this row: 1
- State as of: 2026-12-10

## Level 2: numbers and terms

- 100 real Python files, each with and without a one-line bug.
- 130 sealed pairs and 3,120 blind evaluations in all.
- Bare Claude Haiku 4.5 flags 80.0 percent of the clean files as buggy.
- Bare Claude Sonnet 5.5 flags 8.0 percent of the clean files.

Terms used:

- **Matched pair**: The same file with a bug and without it, so that the reviewer can be compared on both.
- **Sealed corpus**: A test set fixed and hidden before the runs, so that nobody can tune to it.
- **Blind evaluation**: A reviewer judges a file without knowing whether it has a bug.

## Level 3: method, replay, limits

### How it was checked

- The test uses a sealed corpus and blind evaluation, as recorded for this row.
- Bare means the model alone, as named in the source repository.

### Replay

Replay command: not recorded.

### Files and SHA-256

File checksums: not recorded.

### Limits

- The result is not peer reviewed.
- No independent reproduction is recorded.
- I did not re-run the test for this entry.

### History

- 2026-12-05: Repository read for the registry.

### Sources

- [GitHub](https://github.com/antoine-olivier/ai-safety-code-oversight-bench), read 2026-12-05

Shared under CC BY 4.0. A status is a snapshot; compare it with the sources before citing.
