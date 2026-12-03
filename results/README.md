# Results

- `P2_Day1_results.xlsx` to `P2_Day5_results.xlsx` - every table, one workbook per notebook. The addendum sheets in the Day 4 and Day 5 workbooks are the analyses added after the plans (see `protocol/04_amendments.md`).
- `ai4i_clean.csv` - the AI4I file with the derived quantities and the cause of each failure (Day 1).
- `p2_predictions.csv`, `p2_folds.csv` - out-of-fold predictions for all 12 combinations, and the fold of each row (Day 2).
- `p2_explanations.csv` - every explanation of a failure in Part A with its correctness score and checks (Day 3).
- `p2_scania_explanations.csv` - the explanations and checks for the 278 failing trucks in Part B (Day 5).
- `saved_computations/` - the cached explanations and refits read by the Day 4 and Day 5 notebooks, so they need not be recomputed.

These files are derived from the AI4I 2020 and SCANIA Component X datasets (CC BY 4.0).
