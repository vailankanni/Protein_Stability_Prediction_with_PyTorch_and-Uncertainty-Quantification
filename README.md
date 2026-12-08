# Protein Stability Prediction with PyTorch and Uncertainty Quantification

Predicting the change in folding stability (ΔΔG) caused by single point mutations, built up
step by step in PyTorch: from a one-hot MLP baseline to a fine-tuned protein language model,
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
