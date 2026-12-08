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


## The data

I use the **mega-scale protein stability dataset** from
[Tsuboyama et al. 2023, *Nature*](https://www.nature.com/articles/s41586-023-06328-6), which
measured folding stability for hundreds of thousands of mutants using cDNA display proteolysis.
It is freely available on [Zenodo](https://zenodo.org/records/7844779) (CC BY 4.0).

After keeping only single amino-acid substitutions with a measured ΔΔG:
**389,068 mutants across 412 small protein domains.**

| Split | Mutants | Proteins | Mean ΔΔG | SD |
|-------|--------:|---------:|---------:|---:|
| train | 287,964 | 308 | −0.74 | 1.02 |
| val   |  48,038 |  52 | −0.58 | 0.82 |
| test  |  53,066 |  52 | −1.00 | 1.15 |

![ΔΔG distribution](ddg_hist.png)

The distribution is skewed toward destabilizing mutations. Proline substitutions are the
most destabilizing on average (−1.65 kcal/mol), followed by Asp, Gly and Glu.

### An honest split: by protein, not by mutation

Many papers split data randomly by mutation. Two mutants of the same protein share ~99% of their
sequence, so a random split lets the model "memorize" each protein and report inflated scores.

Here, **every protein appears in exactly one split** (grouped by sequence cluster). The test set
contains proteins the model has never seen. That's the realistic scenario, where you'd want to
predict mutations on a *new* protein. Expect lower, but honest, numbers.

## Roadmap

| Step | Model | What it adds | Status |
|------|-------|--------------|--------|
| 0 | Predict the mean | A floor every model must beat | done |
| 1 | **MLP** on one-hot sequences | The simplest neural net: learns which positions and residues matter | in progress |
| 2 | **ESM-2 (transformer) fine-tune** | A protein language model pretrained on millions of natural sequences, using self-attention to capture how residues interact | ⏳ |
| 3 | **Uncertainty: deep ensembles vs. a GP on ESM-2 embeddings** | Which models know when they're wrong? 

## Results (test set: proteins never seen in training)

**Step 0 baseline.** Predicting the training-set mean (−0.74 kcal/mol) for every test mutant
gives an **RMSE of 1.173 kcal/mol**. That's close to the spread of the test data itself
(SD 1.15), as expected for a "model" that knows nothing about the mutation. Every model from here
on must beat this number to show it has learned anything.

*More results will be added as each step is completed.*

## Acknowledgments & License

Data: Tsuboyama et al. 2023 (CC BY 4.0). Code: MIT.
