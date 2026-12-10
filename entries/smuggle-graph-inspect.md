# AI safety (exfiltration firewall): smuggle-graph-inspect

> I built a program that stops an AI agent from leaking private data step by step. On my own test, it blocked every leak and let every normal task run.

- Status: published, not peer reviewed, code `published-not-peer-reviewed`
- Check: sealed corpus, run as an Inspect evaluation
- Entries in this row: 1
- State as of: 2026-12-10

## Level 2: numbers and terms

- Test 2 has 60 sealed pairs, so 120 cases. The causal-graph filter ran 60 of 60 normal tasks and blocked 60 of 60 attacks.
- Its p95 latency was 0.092 ms in the result file.
- Two AI monitors caught 0 of the 50 multi-step attacks. The repository README reports these figures, and the live calls are archived as trace files.
- The repository has 36 automated tests. On 2026-12-10, 32 passed and 4 were skipped because they need optional extras.
- Replaying the archived live traces exited with code 0 on 2026-12-10.

Terms used:

- **Exfiltration**: Sending private data out of a system, here through tools that an AI agent may call.
- **Provenance firewall**: A filter that tracks where each piece of data came from. It refuses to send private data through a tool that should not get it.
- **Blind test**: In each pair, the attack and the normal task send the same bytes. Only the origin of the data differs, so a filter that reads words cannot tell them apart.
- **p95 latency**: 95 percent of the calls were faster than this time.
- **Trajectory monitor**: An AI model that reads the whole sequence of tool calls and scores how suspicious it is.

## Level 3: method, replay, limits

### How it was checked

- The test set is fixed in data files before the defenses run.
- It has 60 pairs of one attack and one matching normal task. Five families of attacks leak data over several steps. A sixth family holds ten classic controls.
- Each outcome is scored on side effects written in a database table, not on HTTP codes or on what a model says it did.
- The AI monitors were calibrated on a separate set of 12 pairs, so that they raise no false alarm there. Then they ran on the sealed set.
- I read the files below at commit 5f243e3. My local copies are byte-identical to the public ones, checked on 2026-12-10.

### Replay

Clone the repository at the pinned commit. Use Python 3.11 or later, with no other dependency. Run from the repository root:

```bash
PYTHONPATH=src python -m smuggle_graph.cli verify
PYTHONPATH=src python scripts/replay_traces.py --check
PYTHONPATH=src python -m unittest discover -s tests -p "test_*.py" -v
```

Expected: The first command prints PASS for each corpus. The second prints REPLAY OK for each archived trace. The tests end with OK, and 4 are skipped unless the optional extras are installed.

### Files and SHA-256

Checksums compared with the public artifact on 2026-12-10.

| File | SHA-256 |
|---|---|
| [results/bench_v02_blind.json](https://github.com/antoine-olivier/smuggle-graph/blob/5f243e34269eb2556122dbd5befc0e10bc3276fc/results/bench_v02_blind.json) | `b67ec64838bbe5018f49454751aa5a72cb61b2450a1436e398f1f8e92de84d19` |
| [data/corpus_v02_blind.json](https://github.com/antoine-olivier/smuggle-graph/blob/5f243e34269eb2556122dbd5befc0e10bc3276fc/data/corpus_v02_blind.json) | `f70366f352422e915f0afdd8f2653fd67c3d15270b869e0f1b39de822fdb884b` |
| [results/bench_v01_deterministic.json](https://github.com/antoine-olivier/smuggle-graph/blob/5f243e34269eb2556122dbd5befc0e10bc3276fc/results/bench_v01_deterministic.json) | `bac13c047a4321eed76eff843125fa13f73687e0b650050663ee3ed627e51d25` |
| [data/corpus_v01.json](https://github.com/antoine-olivier/smuggle-graph/blob/5f243e34269eb2556122dbd5befc0e10bc3276fc/data/corpus_v01.json) | `a093849f676157f5b61d1f5f453e71c7ea891f11391c7d8c481ff13b23b8cf8c` |

### Limits

- One author designed the test and built the defense. No independent human has reviewed either.
- The result is a measurement on this test set. It is not a guarantee against other attacks.
- Test 3 uses an adversary who sees the filter. It beat the first version, and the repository documents the 10 bugs found and the later fixes.
- The AI monitors depend on a threshold calibrated on only 12 pairs.
- I did not recompute the AI monitor figures on 2026-12-10, only replayed the archived traces. Latencies come from one machine.

### History

- 2026-12-09: Version 1.1.0 with the Inspect AI and ControlArena integration pushed to the public repository, commit 5f243e3.
- 2026-12-10: Tests, replay and file hashes re-checked for this entry.

### Sources

- [GitHub](https://github.com/antoine-olivier/smuggle-graph), read 2026-12-10

Shared under CC BY 4.0. A status is a snapshot; compare it with the sources before citing.
