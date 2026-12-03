# Do Stable Explanations Mean Correct Explanations?

Code, analysis plans and results for the paper:

> Chukwu, V.C.; Chukwuemeka, K.C.; Onyia, J.N.; Chilaka, R.C.; Igwe, C.E.; Kazeem, A.A. *Do Stable Explanations Mean Correct Explanations? A Test Against Known Failure Rules in Predictive Maintenance.* Manuscript, 2026.

The study asks whether the checks people use to trust a machine-learning explanation (stability under refitting, agreement between models, agreement between explanation methods) indicate that the explanation is correct.

- **Part A** uses the AI4I 2020 dataset, whose failure labels follow published rules, so every explanation of a failure can be scored against the rule that produced it.
- **Part B** applies the same checks to real trucks in the SCANIA Component X dataset, where the cause of failure is not known, and reports what the checks can and cannot say there.

## Repository contents

| Folder | Contents |
|---|---|
| `protocol/` | The analysis plans and the record of every change made after them, in the order they were written |
| `notebooks/` | The notebooks that reproduce every table and figure, to be run in order (see below) |
| `results/` | The results workbooks and the saved predictions and explanations |
| `figures/` | The figures produced by the notebooks |
| `data/` | Where the two datasets come from and where to put them (the raw data are not included) |

### The analysis plans (`protocol/`)

1. `01_protocol_part_A_AI4I.md`: plan for Part A, written before any model was fitted.
2. `02_AI4I_freeze.md`: what Part A reports and where, fixed when Part A was closed.
3. `03_protocol_part_B_SCANIA.md`: plan for Part B, written before any SCANIA model was fitted.
4. `04_amendments.md`: every choice and change made after the plans, with the reason, and the analyses added after results were seen (labelled exploratory).

The plans were not publicly registered. They are working records, dated, and are given here so that readers can see what was planned and what was not.

## How to reproduce the results

1. Download the two datasets as described in `data/README.md`.
2. Run the notebooks in this order. Each notebook writes the files the next one reads.
   - `P2_Day1_ai4i_rules.ipynb`: checks the AI4I file against the published rules and writes `ai4i_clean.csv`.
   - `P2_Day2_models.ipynb`: fits the three models with random and blocked folds and saves the out-of-fold predictions.
   - Day 3 notebook: computes the explanations, scores them against the rules and tests the three hypotheses (about 40 minutes).
   - Day 4 notebook: sensitivity analyses, global checks and the addenda (including the ten draws of background rows).
   - `P2_SCANIA_preparation.ipynb`: reduces the SCANIA archive to one reading per truck.
   - `P2_Day5_scania.ipynb`: Part B (about 20 to 25 minutes).
3. Compare the new workbooks in `results/` with the ones supplied.

The notebooks were written for Google Colab and also run locally.

### Software

Python 3.13, scikit-learn 1.9.1, XGBoost 3.4.1, shap 0.52.0, LIME 0.2.0.1. The neural network in Part A needs scikit-learn 1.7 or later; the Day 2 to Day 4 notebooks install it if an older version is found. The long computations were run twice from scratch with identical results, and the notebooks were also run with scikit-learn 1.6.1, pandas 2.2.3 and NumPy 2.1.3, where the tables were reproduced.

## Data

Neither dataset is redistributed here. Both are openly available under CC BY 4.0:

- AI4I 2020 Predictive Maintenance Dataset, UCI Machine Learning Repository. https://doi.org/10.24432/C5HS5C
- SCANIA Component X dataset, version 3, Swedish National Data Service. https://doi.org/10.5878/bnh5-ka77

## Licence

The code is released under the MIT Licence (see `LICENSE`). The results files are derived from the two datasets above and are shared under the same CC BY 4.0 terms; please cite the datasets as well as this repository.

## How to cite

Please cite the paper and the archived version of this repository (the DOI is shown on the Zenodo record).

## Contact

Victor Chimaobi Chukwu, Department of Mechanical Engineering, Federal University of Technology Owerri, Nigeria. victorchukwu462@gmail.com. ORCID 0009-0003-3817-4401.
