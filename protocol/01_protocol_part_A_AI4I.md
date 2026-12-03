# Paper 2: analysis protocol for Part A (AI4I), fixed before modelling

Date: 7 October 2026. Written before any model was fitted, so that the scoring rules cannot be tuned to the results. Changes after this date must be recorded here with the reason.

**Title (fixed 7 October):** "Do Stable Explanations Mean Correct Explanations? A Test Against Known Failure Rules in Predictive Maintenance".

**Research question.** When the mechanism behind a failure label is not known, do observable properties of an explanation (stability, agreement across models, agreement across explanation methods) indicate that the explanation is correct?

## Wording

The AI4I rules are the **published label-generating rules** of a synthetic dataset. The paper calls them that, or "known failure rules". It does not call them the true physical cause of failure. "Correct" means "consistent with the label-generating rules".

## Hypotheses

- H1: explanations that are more stable across refits of the same model are more likely to be correct.
- H2: explanations that agree across different model classes are more likely to be correct.
- H3: explanations that agree across explanation methods are more likely to be correct.

Any of the three may fail. A negative result is reported as it stands.

## Data and target

- 10,000 operations. Main target: `Machine failure` (339 failures).
- Each failed row has a cause from Day 1: one rule (HDF, PWF, OSF, TWF), several rules (24 rows), or none recorded (9 rows).
- The 27 rows at exactly 8.6 K (`hdf_edge`) are kept for fitting and reported separately in scoring.

## Feature sets and the reference set for each cause

| Cause | Set R: raw readings (type, air temperature, process temperature, speed, torque, tool wear) | Set P: physical quantities (type, temperature difference, speed, power, strain, tool wear) |
|---|---|---|
| Heat dissipation | air temperature, process temperature, speed | temperature difference, speed |
| Power | torque, speed | power |
| Overstrain | tool wear, torque, type | strain, type |
| Tool wear | tool wear | tool wear |
| Several | union of the sets of the rules that are active | same |
| None recorded | empty: nothing should be singled out | same |

Set R is the main analysis. Set P asks whether giving the model the engineering quantities improves explanations.

## Models

Logistic regression, XGBoost, and a small neural network. Logistic regression cannot represent a product or a two-sided limit from raw readings, so it is expected to be a poor model on Set R; that is deliberate, because H2 needs models that can be wrong in different ways. No further algorithms, no leaderboard.

## Validation

Two schemes, both five-fold, with every row explained by a model that did not see it:

- random folds, stratified by failure;
- blocked folds of consecutive rows. All 115 heat dissipation failures lie in one stretch of the file, so some blocked folds will train with few or none; results are reported per cause for this reason.

Prediction is reported with ROC AUC, average precision, and recall and precision at a threshold chosen on training data only.

## Explanations

Per-row attributions on the model's log-odds for failure:

- exact Shapley values with an interventional background (feasible because there are only six features, so no sampling error from the explainer);
- path-dependent TreeSHAP (XGBoost only);
- LIME.

The two SHAP variants differ precisely when features are correlated (speed and torque: −0.88), which is why both are included.

## Correctness of an explanation (per failed row with a known cause)

1. **Attribution share:** the share of total absolute attribution that falls on the reference set. Continuous, 0 to 1. Main measure.
2. **Top-set match:** of the |T| highest-ranked features, the fraction that are in the reference set T (|T| is the size of the reference set). Reported with its value under random ranking, because with six features chance agreement is high.
3. For rows with no recorded cause: how concentrated the attribution is; no feature set is "right".

Scored separately for rows the model predicts correctly and rows it gets wrong, so that a wrong model is not mistaken for a wrong explanation method.

Global checks, separate from the per-row scores: does the attribution change sign at the published thresholds, and do SHAP interaction values pick out the correct pair of readings?

## Truth-free diagnostics (per row)

- **Stability:** mean similarity of the row's attribution vector across 20 refits on bootstrap resamples of the training data.
- **Model agreement:** mean similarity of the row's attribution vectors between the three models.
- **Method agreement:** mean similarity between the explanation methods for the same model.

Similarity is the Spearman rank correlation of the attribution vectors; cosine similarity is reported as a check.

## Test of the hypotheses

For each diagnostic: Spearman correlation with the attribution share across failed rows, and the AUC for separating correct from incorrect explanations, where "correct" is fixed in advance as an attribution share of at least 0.8. Bootstrap 95% intervals over rows. Reported overall, per cause, per feature set and per validation scheme. No multiple-testing adjustment is claimed to rescue a result; all three hypotheses and all strata are shown.

## Known limits, stated in advance

- One synthetic dataset. What works on AI4I is not thereby shown to work on SCANIA; Part B applies the diagnostics and reports what they say, and the paper says the transfer is an assumption.
- Small numbers per cause (46 to 115 failures; 11 overstrain failures on M and H products), so intervals will be wide.
- Six features only, so set-based scores are coarse.

## Source of this protocol

The Day 1 findings plus an AI-assisted review of the design (7 October), which contributed the "label-generating rules" wording, the three hypotheses, feature-set scoring and the per-row test. Added here beyond that review: chance correction for six features, the attribution-share measure, separating model error from explanation error, the two feature sets, exact Shapley values, and the third model.
