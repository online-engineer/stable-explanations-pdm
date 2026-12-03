# Paper 2: amendments to the protocol

The protocol (`01_protocol_part_A_AI4I.md`, 7 October 2026) is left unchanged. Everything decided or changed after it is listed here with the reason, so that the paper can separate what was planned from what was not.

## Choices the protocol left open (settled during Day 3, before results were examined)

| Item | Choice |
|---|---|
| Background for Shapley values | 100 rows drawn at random from the training fold; the same rows for all three models and all refits in a fold |
| LIME settings | Package defaults: continuous readings discretised into quartile bins, 5,000 samples; product type treated as categorical |
| Refits for stability | 20 bootstrap resamples per fold; the same resamples for all models; random seeds of XGBoost and the neural network change with the resample |
| "Caught" | Predicted probability at or above the median Day 2 threshold for that feature set and model (random folds), applied to both splits |
| Model settings | The settings chosen most often on Day 2, fixed for all refits |
| Method agreement | Exact Shapley against LIME for every model; TreeSHAP comparisons reported separately for XGBoost |
| Model agreement | For each model, the mean similarity of its explanation to those of the other two |
| Unit of the test | Within each model. The protocol said "across failed rows" without saying whether models are pooled; the pooled version is confounded by differences between models and is shown only as a warning |

## Changes made after seeing results

| Change | Reason | Effect |
|---|---|---|
| Rows whose reference set is all six readings are not scored (6 rows, Set R) | Any explanation scores 1 on them | Set R has 324 scored rows, not 330 |
| First draft scored the 9 no-cause failures as share 0 | Coding error, found on reading the first output | Corrected before any result was reported |
| Test repeated with values ranked within cause | The protocol asked for results per cause; causes differ in both correctness and stability | Added as Section 6a of Day 3 |
| Part B (SCANIA) moved from Day 4 to Day 5 | Exact Shapley values cannot be computed for 113 readings; the method needs its own design | Schedule only |

## Analyses added after seeing results (exploratory; to be labelled as such in the paper)

Day 3:

1. The model's predicted probability as a truth-free indicator of correctness.
2. Concentration of the explanation (sum of squared weight shares) as an indicator, and its relation to the two stability measures, to explain why they disagree.

Day 4:

3. Three further stability measures between the protocol's two: rank by size only, overlap of the top three readings, same top reading across refits.
4. "Same top reading" as a third measure of agreement between models and between methods.
5. "The top reading is one of the rule's readings" as a third measure of correctness.
6. The largest-jump criterion for locating a limit, alongside the protocol's sign-change criterion.
7. Exact Shapley values against reference rows that are half failures, to test why exact Shapley values and TreeSHAP change sign at different places.

Robustness checks on Day 4 that vary a protocol setting (bar of 0.6 to 0.9; 5, 10 or 20 refits; top-set match as the outcome) are sensitivity analyses of the planned test, not new hypotheses.

## Protocol items now done

- Global check on limits (sign change): done on Day 4. Result is unfavourable to exact Shapley values with ordinary reference rows and is reported as such, with the explanation in item 7.
- Global check on interaction values: done on Day 4.
- Boundary rows at 8.6 K reported separately: done on Day 4.

## Points the paper must state plainly

1. The protocol named rank correlation as the similarity measure and cosine similarity as a check. The two give opposite answers for H1 (stability). Both are reported. The paper may not present the cosine result as the planned test.
2. Eleven ways of measuring the three checks were examined in the end. The pattern (measures that weight the dominant readings relate to correctness; measures that treat all readings alike do not) is consistent across them, but it was found after the planned test failed and needs confirmation on other data.
3. (Added on Day 5.) Part B's "better supported" rests on top-variable stability, which was an exploratory measure in Part A. Part B therefore applies a finding that has not been confirmed on a second dataset with known rules.

## Software (for the Methods section)

Results were produced with Python 3.13, scikit-learn 1.9.1, XGBoost 3.4.1, LIME 0.2.0.1. The neural network uses per-row weights, which scikit-learn supports from version 1.7; Colab (7 October 2026) shipped an older version and the Day 2 notebook failed there with `BaseMultilayerPerceptron.fit() got an unexpected keyword argument 'sample_weight'`. The Day 2, 3 and 4 notebooks begin with a cell that installs scikit-learn 1.9.1 when the installed version is older than 1.7, and print the versions in use. No analysis code or result changed.

Compatibility check: Days 1 to 4 were run in a separate environment with scikit-learn 1.6.1 (upgraded by the new cell), pandas 2.2.3 and numpy 2.1.3. Day 1's output file, all 120,000 Day 2 predictions, every table in the Day 3 workbook and every table in the Day 4 workbook were identical to the original run (pandas 3.0.5, numpy 2.5.3). The 40-minute Day 3 computation was checked there on one fold, not in full. Not tested: Colab itself, and other XGBoost versions.

## Part B (SCANIA), Day 5

The Part B protocol (`03_protocol_part_B_SCANIA.md`) is left unchanged.

### Corrections to the Part B protocol made before the run

| Item | Correction |
|---|---|
| T1 wording | The protocol said rank and cosine stability are "only weakly related" on AI4I. The AI4I values, computed for the first time after the freeze and before any SCANIA model was fitted, range from -0.06 to 0.72 (logistic 0.29 to 0.72; XGBoost -0.06 to 0.47). "Weakly" was too strong. T1 is reported as numbers next to the AI4I range, with no pass or fail. |
| AI4I reference ranges for T1 to T3 | Computed from the frozen Day 3 results (`proto/ai4i_reference_patterns.csv`) before the SCANIA run. They are descriptive summaries of existing results; no AI4I result was changed. |
| T2 | The protocol states T2 for XGBoost. The table also shows logistic regression, for which AI4I gave positive relations with both stability measures. |

### Choices the Part B protocol left open (settled before the run)

| Item | Choice |
|---|---|
| Similarity measures | Computed on signed attributions over the 23 variables, as in Part A |
| Reference trucks | 100 drawn from the training fold with a fixed seed per fold; the same for both models, all refits and both exact methods |
| LIME | Package defaults (5,000 samples, quartile bins); the yes/no specification columns declared categorical; column weights added up to the 23 variables |
| Refits | 20 bootstrap resamples per fold, the same for both models; XGBoost's random seed changes with the resample |
| "Caught" | Decision threshold chosen on the inner folds of each training fold (Report 1). The explanation runs use fixed settings and do not use a threshold |
| Tree method check | The notebook stops if interventional TreeSHAP and full enumeration differ by more than 0.001 on a six-column model (observed 7e-7) |

### Analyses added after seeing the Day 5 results (exploratory)

1. Share of the model's columns belonging to each kind of variable, next to the share of the weight. Reason: the histograms hold 61% of the weight and 61% of the columns.
2. Agreement on the top variable "expected if unrelated", computed from how often each variable is named top, replacing the cruder 1 in 23 used in the first run of the notebook.
3. Among better-supported explanations, the share whose top variable is age.
4. AUC of parts of Set C (age only, specifications only, both, measurements only).

None of these changes a number in the five planned reports.

### Not triggered

The protocol's flag for a model with little signal (AUC below 0.60) did not apply (AUC 0.70 to 0.71). A second analysis on the training trucks was therefore not run.

### Software for Part B

Python 3.13, scikit-learn 1.9.1, XGBoost 3.4.1, shap 0.52.0, LIME 0.2.0.1. The notebook was run twice from scratch with identical results.

Compatibility check: the notebook was also run in full in a separate environment with scikit-learn 1.6.1, pandas 2.2.3 and numpy 2.1.3 (the versions Colab shipped on 7 October 2026). The saved attributions were identical and every table of the workbook agreed to 3e-17. Day 5 uses no neural network, so it needs no scikit-learn update. Not tested: Colab itself, the upload step, and other XGBoost or shap versions.

## Manuscript stage (7 October 2026, after both parts were closed)

The first full draft was checked by an independent review against the result files. The review led to the following.

### Analyses added after the AI4I freeze

The freeze note said no further analysis would be added to Part A. Three summaries were added all the same, because the review showed that the draft could mislead without them. They use only the saved explanations (no model refitted, no earlier number changed) and are in an addendum at the end of the Day 4 notebook, with four new sheets in `P2_Day4_results.xlsx`. All three make the paper's claims weaker or more precise, none stronger.

| Addition | Result |
|---|---|
| Tests with values ranked within cause, extended to stability by cosine and by top reading (Day 3 had done this for the three planned checks only) | Stability by rank 0 positive, 3 unclear, 9 negative; by cosine 7, 3, 2; by top reading 7, 1, 4. So part of the cosine result (11 of 12 without ranking) reflects differences between failure types |
| Share of correct explanations (bar 0.8) by explanation method, XGBoost | Exact Shapley 38 to 58%; TreeSHAP 2 to 6%; LIME 2 to 27%. Without tool wear failures, exact Shapley 43 to 67% |
| Boundary rows at 8.6 K under blocked folds | No difference from other heat dissipation failures (50% against 53%; 75% against 76%), unlike random folds (50% against 75%; 75% against 94%) |

### Corrections of earlier statements

1. **The "stand-in" interpretation is withdrawn as a finding.** Earlier notes said that XGBoost "uses torque as a stand-in for speed" where it gives torque the largest attribution for a heat dissipation failure. This was never tested. The review found an alternative that is at least as plausible: 14 of the 15 such operations have a power above 8,000 W (7 of the other 91), so the weight on torque may reflect nearness to the upper power limit, which the same model also predicts. The same applies to the speed-torque interaction in overstrain failures (it is the power rule's pair). The paper now states both readings and decides for neither. What stands: these explanations put most weight on a reading outside the rule, are incorrect by the bar, and are as stable as the others (median cosine stability 0.98 against 0.98).
2. **SCANIA dataset DOI.** Version 3 is doi:10.5878/bnh5-ka77. The DOI 10.5878/jvb5-d390 given in the preparation notebook and the notes is version 2. Corrected in the notebook text and used in the paper.
3. **LIME's scale.** LIME explains the predicted probability, not the log-odds. Earlier notes say all explanations are on the log-odds scale; that holds for the two Shapley methods only.
4. **"Caught" in the correctness tables** uses the explained models (fixed settings) and the median random-fold threshold, so its counts differ from the tuned models of Day 2 (for example 207 against 192 for XGBoost, Set P, blocked folds).
5. **Seed dependence.** One verdict count differs between the Day 3 and Day 4 bootstraps (method agreement by cosine: 1, 6, 5 against 2, 5, 5). Two intervals in the planned test have a lower bound within 0.004 of zero.

### Points the paper must state plainly (continued)

4. Do not call the torque attributions a stand-in effect. Say "a reading outside the rule", and give both possible readings.
5. The cosine-stability result weakens within cause (7 of 12 positive). Say so wherever the 11 of 12 is quoted in the Discussion or Conclusions.
6. "About half correct" applies to exact Shapley values only.

## Second review of the draft (7 October 2026, afternoon)

A further AI-assisted review of the draft raised more points. The authors decided to run A and B, not to run C, and then to stop. Record of what was decided and done:

### Design, fixed before anything was run

- **A. Sensitivity analysis (AI4I, exact Shapley values only).** Two alternatives to the original 100 background rows: a different random 100, and a random 500, the same for all models in a fold. Reported per setting, whatever it shows: share of correct explanations under each, how many explanations change between correct and incorrect, and the counts of the planned stability test (rank and cosine) with correctness scored against the new rows. Stability itself not recomputed.
- **B. Chance baseline (SCANIA).** Within each refit, shuffle which truck gets which top variable, 1,000 times, and compare the observed agreement across refits with that.
- **C. Test of the two readings of the torque attributions: not run.** Left as a stated limitation. Reasons: the 15 cases were selected after seeing the result, and the proposed test would not separate the two readings cleanly.

This entry was written after the runs; the design was fixed before them. Two things were added to the output of A after the first run, without any new draw: the direction of the changes (became correct, became incorrect) and the per-setting test results, plus the rank correlation of shares, which had not been named in advance.

### Results

A (sheets "Addendum, reference rows", "... tests", "Addendum, ref rows per setting" in `P2_Day4_results.xlsx`):

- The refitted models reproduce the saved explanations exactly (largest difference 0.0).
- Attribution shares keep their order (rank correlation with the original 0.98 to 1.00), but 1 to 24 of the 324 or 330 explanations per setting change between correct and incorrect.
- Share of correct explanations: moves by at most 2.4 points in 11 of 12 settings and by 5.6 in the other (XGBoost, Set R, blocked folds: 42.6% originally, 48.1% and 46.6%; 20 became correct and 2 incorrect with the other 100 rows). XGBoost range over the four settings: 40 to 58% and 39 to 58%, against 38 to 58%.
- Planned test with the new scores: stability by rank 3 positive, 5 unclear, 4 negative (another 100) and 4, 4, 4 (500), against 3, 5, 4; the one change is logistic regression, Set R, blocked folds, whose lower bound moves from -0.008 to +0.004. Stability by cosine 11, 0, 1 in all three.

B (sheet "Addendum, chance reference" in `P2_Day5_results.xlsx`; two rows of Table 10):

- Mean share of refit pairs naming the same top variable: observed 0.55, 0.46, 0.42, 0.36 (C logistic, C XGBoost, N logistic, N XGBoost); shuffled 0.22, 0.23, 0.16, 0.19; no shuffle of 1,000 reached the observed value. Under shuffling practically no truck reaches the 80% level (observed 29.9, 10.1, 8.3, 5.8%).
- Reading: stability is above chance. This is a low bar (all refits explain the same truck from overlapping samples) and says nothing about correctness.

### What an independent check of version 2 added (not in the paper as numbers)

The reviewer of the changed passages ran four further draws of background rows with its own code. For XGBoost, Set R, blocked folds they gave 45.1, 47.8, 52.5 and 48.8%, so the original 42.6% is the lowest of seven draws and the largest move was 9.9 points; other settings moved by up to 3.7 points. Across those draws stability by rank was positive in 3 to 6 settings and negative in 3 to 4; stability by cosine was positive in 11 of 12 every time. These draws go beyond the fixed design and are not reported in the manuscript. Their consequence is: the manuscript no longer says the exact Shapley values have "no sampling error", says that two draws do not bound the effect, and treats correctness as depending on the background rows.

### Other changes in version 2 of the manuscript

- "the first" removed from the contributions ("to our knowledge has not been reported before").
- Stated: with the six excluded failures included, the share of correct explanations in Set R would be 0.8 to 1.6 points higher; the nine failures with no type were kept as failures in fitting; Part B does not test H1 to H3.
- Added to the Discussion and Limitations: Bilodeau et al.; LIME run once with a fixed seed; correctness is a joint property of model, method and background rows.
- "Reference rows" renamed "background rows" throughout, to keep them apart from the "reference set" of a rule. B is called a chance baseline, A a sensitivity analysis.
- Two points from that review were not adopted because they are wrong: that excluding the six failures or including tool wear failures inflates the correctness rates (both lower them), and that Part B redefines the checks and tests the same hypotheses.

## Ten draws of background rows (7 October 2026, evening)

The authors decided to replace the two-draw sensitivity analysis by a ten-draw one. **This entry was written before the run.**

Design:

- Ten draws of 100 background rows per fold, the same for all three models: draw 1 is the original, draw 2 is the alternative already run ("Another 100 rows"), draws 3 to 10 are new, with fixed seeds. The single draw of 500 rows already run is kept and reported beside them. No result already reported is dropped.
- Exact Shapley values only; models refitted exactly as before; stability not recomputed.
- Reported for each of the 12 settings, whatever it shows: the share of correct explanations in each draw, with mean, standard deviation, lowest and highest; the number of explanations that are correct in all ten draws, incorrect in all ten, or vary; and the planned stability test (rank and cosine) with correctness scored against each draw, as counts of positive, unclear and negative settings per draw.
- The four extra draws run by the independent reviewer are not used.
- After this, nothing more is added unless a journal reviewer asks.

### Results of the ten draws (written after the run)

Sheets "Addendum, ten draws" and "Addendum, ten draws tests" in `P2_Day4_results.xlsx`; Table A6 and Section 3.5 of the manuscript. The refitted models again reproduced the saved explanations exactly, and every earlier sheet of the workbook is unchanged.

| Setting | Original draw | Mean of ten | SD | Lowest to highest | 500 rows | Status varies |
|---|---|---|---|---|---|---|
| R, random, logistic | 12.3 | 12.7 | 0.5 | 12.0 to 13.3 | 12.3 | 22 of 324 |
| R, random, XGBoost | 58.3 | 57.5 | 0.9 | 55.9 to 58.6 | 57.7 | 48 |
| R, random, neural network | 27.5 | 27.6 | 0.9 | 25.6 to 28.7 | 28.1 | 57 |
| R, blocked, logistic | 13.6 | 12.9 | 0.6 | 12.0 to 13.9 | 13.0 | 15 |
| R, blocked, XGBoost | 42.6 | 45.8 | 1.7 | 42.6 to 48.1 | 46.6 | 71 |
| R, blocked, neural network | 17.0 | 17.7 | 1.6 | 15.1 to 20.7 | 18.8 | 42 |
| P, random, logistic | 3.3 | 2.9 | 0.4 | 2.7 to 3.6 | 2.7 | 4 of 330 |
| P, random, XGBoost | 46.1 | 48.0 | 0.8 | 46.1 to 49.1 | 47.9 | 29 |
| P, random, neural network | 22.4 | 23.1 | 0.7 | 21.8 to 24.2 | 23.3 | 21 |
| P, blocked, logistic | 2.4 | 2.6 | 0.2 | 2.4 to 3.0 | 2.7 | 6 |
| P, blocked, XGBoost | 37.9 | 39.2 | 1.5 | 36.4 to 40.9 | 38.8 | 39 |
| P, blocked, neural network | 17.3 | 17.6 | 0.8 | 16.4 to 19.1 | 17.3 | 31 |

- Standard deviation across draws 0.2 to 1.7 points; lowest-to-highest difference 0.6 to 5.6 points, largest for XGBoost and the neural network on Set R under blocked folds. For XGBoost there the original draw is the lowest of the ten.
- XGBoost mean of ten draws: 39 to 58% over the four settings (original draw 38 to 58%). The headline range stands.
- 4 to 71 explanations per setting are correct with some draws and incorrect with others (up to 22% of the scored failures).
- The 500-row draw lies inside the range of the ten draws in all 12 settings.
- Planned test, scored against each draw: stability by rank positive in 3 to 5 settings and negative in 4 in every draw; stability by cosine positive in 11 of 12 in every draw. The conclusions do not depend on the draw.

The two-draw text and table of version 2 are replaced by this in version 3. The analysis of both parts is now closed.
