# Constant-weight codes: brouwer-superseded-2

> Two code records that I found were later beaten by other people, so they are no longer records.

- Status: was a record or accepted, since beaten, code `superseded`
- Check: second checker written by DeepSeek V4.1 Flash (29 October 2026), with negative controls
- Entries in this row: 2
- State as of: 2026-12-10
- DOI: [10.5281/zenodo.23776838](https://doi.org/10.5281/zenodo.23776838)

## Level 2: numbers and terms

- For n=22, d=6, w=10: mine had 2184 words. The table now lists 2188 words, by Habersang, table code Ha.
- For n=30, d=10, w=13: mine had 940 words. The table now lists 945 words, by Meadows, table code Mea.
- Both cells carried my credit Ol when I read the table on 2026-11-17.

Terms used:

- **Binary constant weight code**: A list of words made of 0s and 1s. All words have the same length n and exactly w ones.
- **Distance d**: Any two words of the list differ in at least d positions.
- **Beaten**: Someone published a larger list for the same n, d and w. My list is still valid, but it is no longer the largest known.

## Level 3: method, replay, limits

### How it was checked

- These two files come from the same deposit as the bounds in the related entries.
- They were checked in the same way: two exact checkers and four corrupted control copies.
- On 2026-12-10 I recomputed the checksums of both files. They match the list kept by Zenodo.

### Replay

Download the deposit from the DOI. Then run these commands in its folder, with Python 3.10 or later and numpy.

```bash
python -I check_codes.py a22.6.10.2184H a30.10.13.940H
python -I verify_deepseek.py a22.6.10.2184H a30.10.13.940H
```

Expected: Both commands accept the two files. The codes are valid, only no longer the largest known.

### Files and SHA-256

Checksums compared with the public artifact on 2026-12-10.

| File | SHA-256 |
|---|---|
| [a22.6.10.2184H](https://zenodo.org/records/23776838/files/a22.6.10.2184H) | `11f47e97ec9d08662f027d0515d34fe72cb1c5b91e0673cd24b9cfcea811ac01` |
| [a30.10.13.940H](https://zenodo.org/records/23776838/files/a30.10.13.940H) | `3cbbab81df21c1f12a070254435e72480672ccc2810198423aeff10160ec69ab` |

### Limits

- Beaten says only that a larger list is now listed. It does not say that my list is wrong.
- The values and credits of other people come from the table on the dates below. The table is the reference, not this entry.
- I did not re-run the checkers on 2026-12-10, only the checksums.

### History

- 2026-10-29: Deposit published on Zenodo.
- 2026-11-17: Table read: 2184 words and 940 words, both credited Ol.
- 2026-11-22: Table read: 2186 words, code Mi, and 941 words, code Bo. The change happened between 2026-11-17 and 2026-11-21.
- 2026-12-04: Table read: 2188 words, code Ha, and 945 words, code Mea.

### Sources

- [Brouwer table](https://aeb.win.tue.nl/codes/Andw.html), read 2026-12-04

### Related entries

- [brouwer-cells-3](brouwer-cells-3.md)

Shared under CC BY 4.0. A status is a snapshot; compare it with the sources before citing.
