# Constant-weight codes: brouwer-cells-3

> Three codes that I found are still the largest known for their size in a public table, as I read it on 4 December 2026.

- Status: record accepted in a reference table, code `record-accepted`
- Check: second checker written by DeepSeek V4.1 Flash (29 October 2026), with negative controls
- Entries in this row: 3
- State as of: 2026-12-10
- DOI: [10.5281/zenodo.23776838](https://doi.org/10.5281/zenodo.23776838)

## Level 2: numbers and terms

- For n=27, d=6, w=11: a list of 19344 words.
- For n=30, d=10, w=11: a list of 514 words.
- For n=32, d=10, w=9: a list of 307 words.
- Table read on 2026-12-04: these three cells still carry my credit, Ol.
- The other bounds of the same deposit have been beaten. See the related entries.

Terms used:

- **Binary constant weight code**: A list of words made of 0s and 1s. All words have the same length n and exactly w ones.
- **Distance d**: Any two words of the list differ in at least d positions.
- **Lower bound**: For given n, d and w, a list of a certain size exists. So the largest possible list is at least that big.
- **Brouwer's table**: A public table of the best known list sizes. The link is in the sources. A cell credited Ol is one of mine.

## Level 3: method, replay, limits

### How it was checked

- Each code file lists one word per line, in the table's base-16 format.
- Two exact checkers read the same files. They test the length, the weight, distinct words, the number of words and every pairwise distance.
- The first checker, check_codes.py, was written by me. The second, verify_deepseek.py, was written by DeepSeek V4.1 Flash from the statement and the file format only. It never saw the first checker.
- A third script writes four corrupted copies of a code file. Both checkers must reject all four.
- On 2026-12-10 I recomputed the checksums of all 17 files in the deposit. All match the list published with the deposit and the list kept by Zenodo.

### Replay

Download the deposit from the DOI. Then run these commands in its folder, with Python 3.10 or later and numpy. The star needs a POSIX shell; on Windows, list the files.

```bash
python -I check_codes.py *H
python -I verify_deepseek.py *H
python -I make_controls.py a22.6.10.2184H controls
python -I check_codes.py controls/dup/a22.6.10.2184H
```

Expected: The first two commands accept every code file. The last must print FAIL and exit with code 1, like the three other control copies.

### Files and SHA-256

Checksums compared with the public artifact on 2026-12-10.

| File | SHA-256 |
|---|---|
| [a27.6.11.19344H](https://zenodo.org/records/23776838/files/a27.6.11.19344H) | `38c256e1e460596910b64353b86f3b59c0ec7bcdd6ffa551be2eeb8c13668037` |
| [a30.10.11.514H](https://zenodo.org/records/23776838/files/a30.10.11.514H) | `d97b0e1d08666559125c3148c97fe887a9a53521dd9115beaac26edd15e77ef3` |
| [a32.10.9.307H](https://zenodo.org/records/23776838/files/a32.10.9.307H) | `8b6d798d525b173862d04d45de591d648a97973da74b189df0e8c82b66b46476` |
| [check_codes.py](https://zenodo.org/records/23776838/files/check_codes.py) | `c9f07e92339b0508ba8532f1a27c4d10306bb0942fe0e925b2c6f1e7dfdfa91d` |
| [verify_deepseek.py](https://zenodo.org/records/23776838/files/verify_deepseek.py) | `1978a0fd199effaf57a34cae993faf576b2d04cbc0aed54224d96119ec72a8bb` |

### Limits

- A lower bound shows that a list of that size exists. It does not show that no larger list exists.
- The table belongs to someone else and changes. This entry is a snapshot of 2026-12-04, and any of these cells can be beaten later.
- A listing in the table is the maintainer's acceptance. It is not a peer review.
- Both checkers test the stated properties of each file. One was written by an AI model, the other by me.
- How the codes were found is not described here. I did not re-run the checkers on 2026-12-10, only the checksums.

### History

- 2026-10-29: Deposit published on Zenodo.
- 2026-11-17: Table read: the bounds of the deposit are listed under the credit Ol.
- 2026-12-04: Table read: three of them still carry the credit Ol. The others were beaten.

### Sources

- [Brouwer table](https://aeb.win.tue.nl/codes/Andw.html), read 2026-12-04

### Related entries

- [brouwer-superseded-2](brouwer-superseded-2.md)

Shared under CC BY 4.0. A status is a snapshot; compare it with the sources before citing.
