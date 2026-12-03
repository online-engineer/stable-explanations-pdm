# Notebooks

Run in this order (each writes the files the next one reads):

1. `P2_Day1_ai4i_rules.ipynb` - checks the AI4I file against the published rules; writes `ai4i_clean.csv`.
2. `P2_Day2_models.ipynb` - fits the three models with random and blocked folds; writes `p2_predictions.csv` and `p2_folds.csv`.
3. `P2_Day3_explanations.ipynb` - explanations, scoring against the rules, and the planned test (about 40 minutes); writes `p2_explanations.csv` and `p2_day3_cache.npz`.
4. `P2_Day4_robustness.ipynb` - sensitivity analyses, global checks and the addenda, including the ten draws of background rows.
5. `P2_SCANIA_preparation.ipynb` - reduces the SCANIA archive to one reading per truck (`scania_reduced.parquet`).
6. `P2_Day5_scania.ipynb` - Part B (about 20 to 25 minutes); writes `p2_scania_explanations.csv` and `p2_day5_cache.npz`.

The notebooks are saved with their outputs.
