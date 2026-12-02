# CellGemma knockdown check

**A small, independent check of Google's open CellGemma model on gene knockdowns
from the held-out lists of the Virtual Cell Challenge. Google's report says the Test-list
genes were kept out of training; it does not say so for the Validation-list genes.**

[CellGemma](https://huggingface.co/google/cellgemma-e4b) (released 2026-12-01) predicts how
human cells respond to drugs and gene changes. This repo runs the released weights on a
laptop and uses real K562 data to ask 2 questions:

1. Does it beat simple averages?
2. Does each prediction fit the gene that was knocked down better than it fits other genes?

**Status: the plan, code and scorer are committed first. There are no results yet.**
The tests and pass rules are in [PLAN.md](PLAN.md).

This is a proof of concept: 20 genes, 1 cell line, 1 control cell and 1 sample per gene,
8-bit weights. It is not a replication of the paper's benchmark. Independent work, not
affiliated with Google, the Arc Institute or the data authors.

## Credits and licenses

- Model: `google/cellgemma-e4b`, Apache 2.0. Code adapted from its model card is listed in [NOTICE](NOTICE).
- Real data: K562 essential-gene Perturb-seq, Replogle et al. 2022, CC BY 4.0,
  [figshare](https://doi.org/10.25452/figshare.plus.20029387).
- Gene lists: Arc Institute Virtual Cell Challenge 2025.
- Everything else here: MIT. Model weights and raw data are not included; `scripts/get_files.sh` downloads them.
