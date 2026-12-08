# From MLP to ESM-2: Predicting Mutation Effects on Protein Stability

**Can a neural network look at a protein sequence and tell you whether a single mutation will
make the protein fall apart?** This project builds that model from scratch in PyTorch, step by
step, from the simplest possible baseline up to a fine-tuned protein language model. At each
step I ask how well the model knows what it *doesn't* know.

---

## Why this matters

Proteins only work when they fold into the right 3D shape. A single amino-acid change can
destabilize that fold, which can cause disease, ruin an enzyme in a manufacturing process, or
sink a drug candidate. The change in folding free energy caused by a mutation is called
**ΔΔG** (kcal/mol):

- **ΔΔG < 0** → the mutation **destabilizes** the protein (the common case)
- **ΔΔG > 0** → the mutation **stabilizes** it (rare, and valuable for protein engineering)

Measuring ΔΔG in the lab is slow and expensive. Predicting it from sequence alone lets you screen
thousands of mutations computationally before touching a pipette.

## Why I'm building this

During my PhD I combined **molecular dynamics simulations** with **Gaussian process (GP)
surrogate models** to predict membrane properties. GPs are excellent with small datasets and give
honest uncertainty, but they don't scale to hundreds of thousands of data points and can't learn
features directly from raw sequences.

Deep learning is the opposite. So this project asks a question that comes straight out of my
research: **when do deep learning models beat GPs, and how well does each one know when it's
wrong?**


## Data

[Tsuboyama et al. 2023, *Nature*](https://www.nature.com/articles/s41586-023-06328-6)
mega-scale cDNA display proteolysis dataset (~776k measurements over hundreds of small
domains), released on [Zenodo](https://zenodo.org/records/7844779) under CC BY 4.0.

After filtering to single substitutions with a numeric ΔΔG: **389,068 mutants from 412 proteins**.

| Split | Mutants | Proteins | Mean ΔΔG | SD |
|-------|--------:|---------:|---------:|---:|
| train | 287,964 | 308 | −0.74 | 1.02 |
| val   |  48,038 |  52 | −0.58 | 0.82 |
| test  |  53,066 |  52 | −1.00 | 1.15 |

![ΔΔG distribution](ddg_hist.png)

The distribution is skewed toward destabilizing mutations. Proline substitutions are the
most destabilizing on average (−1.65 kcal/mol), followed by Asp, Gly and Glu.

## Results (protein-held-out test set)

**Baseline.** Predicting the training-set mean (−0.74 kcal/mol) for every test mutant gives an
RMSE of **1.173 kcal/mol**. This is close to the test-set standard deviation (1.15), as expected
for a model that captures no mutation-specific information. It's slightly higher because the
test proteins are more destabilization-prone than the training proteins (mean −1.00 vs −0.74).
Every model that follows must beat this floor to show it has learned anything.
