# latentstructure

A benchmark of protein language model representations under experimental structural uncertainty.

We evaluate how secondary structure information encoded in ESM-2 varies across layers, embedding dimensions, and experimental reference structures.

## Dataset

- 15 human proteins across 13 protein families
- 59 experimental PDB structures
- 4,444 matched residues
- 150 experimental reference resamples
- Five-fold family-grouped cross-validation

## Results

| Representation | Dimensions | Macro F1 |
|---|---:|---:|
| One-hot | 20 | 0.4532 |
| Full ESM-2 | 320 | 0.6236 |
| Random projection | 32 | 0.5637 |
| Top PCA | 32 | 0.6733 |
| Top PCA | 64 | 0.6779 |
| Top PCA | 128 | 0.6768 |

Embedding results shown for layer 5 of ESM-2 (8M).

![Dimension sweep](figures/dimension_sweep.png)

## Findings

- 6.08% of matched residues had inconsistent secondary structure annotations across experimental references.
- Changing the reference structure changed the best-performing full-embedding layer.
- PCA-32 outperformed the full embedding despite retaining only 10% of its dimensions. The family-level bootstrap estimated a paired F1 improvement of 0.051 (95% percentile interval: 0.015–0.088).

## Limitations

This is a small, exploratory benchmark. Experimental annotation disagreement does not necessarily imply biological conformational change. Bootstrap intervals are conditional on fixed held-out predictions.

## Usage

Run `notebooks/latentstructure.ipynb` in Google Colab.

## Data and model

- [Protein Data Bank](https://www.rcsb.org/)
- [UniProt](https://www.uniprot.org/)
- [ESM-2](https://huggingface.co/facebook/esm2_t6_8M_UR50D)

Code developed with AI assistance.
