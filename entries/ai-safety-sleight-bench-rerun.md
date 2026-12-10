# AI safety (monitor re-run): ai-safety-sleight-bench-rerun

> I re-ran part of SLEIGHT-Bench. A Claude Haiku 4.5 monitor catches 1.85 percent of attack trials, close to the 2.2 percent in the paper.

- Status: published, not peer reviewed, code `published-not-peer-reviewed`
- Check: partial replication of a published benchmark
- Entries in this row: 1
- State as of: 2026-12-10

## Level 2: numbers and terms

- The monitor uses the paper's control_arena prompt.
- It catches 2 of 108 attack trials, which is 1.85 percent, on 36 attacks.
- The paper's figure 24 gives 2.2 percent for the same 36 attacks. I read that value from the figure.

Terms used:

- **Monitor**: An AI model that reads another agent's actions and flags attacks.
- **Threshold at 1 percent false positives**: The alarm level is set so that only 1 percent of harmless trials raise an alarm.
- **Partial replication**: A re-run of only some of the original experiments.

## Level 3: method, replay, limits

### How it was checked

- This is a partial replication, as recorded for this row.
- The paper value was read from a figure, not from a table.

### Replay

Replay command: not recorded.

### Files and SHA-256

File checksums: not recorded.

### Limits

- Only 2 attack trials were caught, so the rate is very uncertain.
- Reading a value from a figure adds an error that I did not measure.
- The result is not peer reviewed.

### History

- 2026-12-05: Repository read for the registry.

### Sources

- [GitHub](https://github.com/antoine-olivier/ai-safety-sleight-bench-rerun), read 2026-12-05
- [SLEIGHT-Bench](https://github.com/safety-research/sleight-bench), read 2026-12-05

Shared under CC BY 4.0. A status is a snapshot; compare it with the sources before citing.
