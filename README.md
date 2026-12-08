# Protein Stability Prediction with PyTorch and Uncertainty Quantification

Predicting the change in folding stability (ΔΔG) caused by single point mutations, built up
step by step in PyTorch. From a one-hot MLP baseline to a fine-tuned protein language model
ending with a comparison of deep-learning uncertainty against a Gaussian process.

During my PhD I combined molecular dynamics simulations with Gaussian process surrogate
models to predict membrane properties. This project carries that sequence-to-property
approach over to protein stability, and asks a question from that work: when do deep
learning models beat GPs, and how well does each one know what it doesn't know?
Each step is written from scratch and kept small enough to read in one sitting.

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
