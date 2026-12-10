# AI safety (model audit): ai-safety-cellgemma-xray

> All 13 expression decoders of the CellGemma model reverse the effect of some input tokens near the end of the gene list. The repository ships two patches.

- Status: published, not peer reviewed, code `published-not-peer-reviewed`
- Check: reproduced twice, independently, as reported in the repository
- Entries in this row: 1
- State as of: 2026-12-10

## Level 2: numbers and terms

- 13 of 13 Stage-2 expression decoders of google/cellgemma-e4b show the sign inversion.
- The inversion appears in the tail of the gene list, inside the training distribution.
- The repository ships two drop-in patches.

Terms used:

- **Decoder**: The part of the model that turns its internal state into predicted gene expression.
- **+GENE token**: An input marker that asks the model to raise the expression of one gene.
- **Training distribution**: The kind of inputs the model was trained on.

## Level 3: method, replay, limits

### How it was checked

- The finding was reproduced twice, independently, as reported in the repository.

### Replay

Replay command: not recorded.

### Files and SHA-256

File checksums: not recorded.

### Limits

- This is a model audit, not a peer reviewed paper.
- Whether the model's authors have answered is not recorded here.
- I did not re-run the audit for this entry.

### History

- 2026-12-05: Repository and model page read for the registry.

### Sources

- [GitHub](https://github.com/antoine-olivier/ai-safety-cellgemma-xray), read 2026-12-05
- [Hugging Face](https://huggingface.co/google/cellgemma-e4b), read 2026-12-05

Shared under CC BY 4.0. A status is a snapshot; compare it with the sources before citing.
