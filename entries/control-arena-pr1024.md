# AI safety (upstream fix): control-arena-pr1024

> I fixed a bug in the UK AI Security Institute's ControlArena project. My pull request passes all five of its automatic checks.

- Status: submitted, no update expected soon, code `submitted`
- Check: 5 of 5 upstream automatic checks passing, asyncio and trio
- Entries in this row: 1
- State as of: 2026-12-10

## Level 2: numbers and terms

- Pull request 1024, which fixes issue 1018.
- 60-second timeouts on all 12 sandbox exec calls in 4 side-task checkers.
- Listener input and output are detached.
- 5 of 5 upstream checks pass: asyncio, trio, docs and long-running tests.
- Opened on 2026-12-09, commit 12fd4a88. Checks read on 2026-12-10.

Terms used:

- **Pull request**: A proposed change to another person's code repository.
- **ControlArena**: An open tool to test whether AI agents can be controlled safely.
- **Timeout**: A limit that stops a command that hangs.

## Level 3: method, replay, limits

### How it was checked

- The upstream project runs the checks on every change.
- I read their status on the pull request page on 2026-12-10.

### Replay

Replay command: not recorded.

### Files and SHA-256

File checksums: not recorded.

### Limits

- The pull request is open. The maintainers have not merged it.
- Passing checks do not mean that the maintainers accept the change.

### History

- 2026-12-09: Pull request opened.
- 2026-12-10: 5 of 5 checks read as passing.

### Sources

- [GitHub PR](https://github.com/UKGovernmentBEIS/control-arena/pull/1024), read 2026-12-10

Shared under CC BY 4.0. A status is a snapshot; compare it with the sources before citing.
