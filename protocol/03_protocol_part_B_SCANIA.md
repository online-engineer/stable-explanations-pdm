# Paper 2: protocol for Part B (SCANIA), fixed before any SCANIA model is fitted

Date: 7 October 2026. Written after the AI4I analysis was frozen (`02_AI4I_freeze.md`) and before any model was fitted to SCANIA data. Only descriptive checks of the data and a tool check on other data were done first; they are listed at the end. Changes after this date go into `04_amendments.md`.

## Purpose

Part A tested truth-free checks where the label-generating rules are known. Part B applies the checks to real fleet data where they are not known. It asks: what do the checks say about explanations of real failure predictions, and do the patterns found on AI4I reappear?

Part B cannot say whether any explanation is correct. No explanation is called "correct". The words used are "more stable", "more concordant", "more concentrated", "better supported by the checks". That the AI4I findings carry over to trucks is an assumption, stated as one.

## Data and target

- The 10,091 trucks for which the data providers supply a time-to-failure class (the validation and test files of SCANIA Component X, version 3), each with its last available reading.
- Target: within 48 time steps of a failure (classes 1 to 4) against not (class 0). 278 trucks (2.75%), close to AI4I's 339 of 10,000.
- The training file (23,550 trucks) is not used. Its labels would have to be built by us from the reduced file, and that construction makes age a spurious predictor: the positives would be last readings (median age 204 time steps) and the negatives random earlier readings (median age 86), whereas in the providers' labelled trucks age is similar across classes (medians 141 to 195). Using the providers' own labels avoids this. Cost: a smaller sample, and only the last reading per truck.

## Unit of explanation

23 variables: the 14 anonymised measurements (6 histograms with 10 to 36 bins, 8 single counters), age (the time step of the reading), and the 8 vehicle specifications. Attributions of the columns belonging to one variable are added together. All checks are computed on these 23 values per truck.

## Two feature sets (the counterpart of raw readings and physical quantities)

- **Set C, as recorded:** the 105 cumulative measurement columns, age, specifications.
- **Set N, normalised for age:** each counter divided by age (a rate); for each histogram its total divided by age and each bin as a share of the total; age; specifications. All measurements are running totals (verified: every column of every training truck is non-decreasing), so in Set C they partly restate age.

In both sets: counts and rates enter as log(1 + value); missing values are replaced by the training-fold median; specifications are one-hot coded with values seen in fewer than 100 training trucks pooled. The number of readings per truck is not used as a predictor.

## Models and validation

Logistic regression and XGBoost only (stated when the two-dataset design was proposed). Balanced class weights. Five stratified folds, seed 42; every truck is predicted and explained by models that did not see it. Trucks are independent, so there is no blocked split. Settings chosen on three inner folds of the training data by average precision (logistic C from 0.01, 0.1, 1; XGBoost 300 trees, depth 2, 3, 4, learning rate 0.05, 0.1); the settings chosen most often are then fixed for the explanation runs. Decision threshold: best F1 on the inner folds.

## Explanations

On the log-odds of the model, against 100 reference trucks drawn from the training fold (the same for both models and all refits in a fold):

- **Exact Shapley values.** XGBoost: interventional TreeSHAP, which is exact for tree models at any number of columns (checked against full enumeration on AI4I: largest difference 2e-6). Logistic regression: closed form.
- **LIME**, package defaults.
- **Path-dependent TreeSHAP** (XGBoost only).

Explained: the 278 trucks within 48 time steps of a failure, as the failed rows were in Part A.

## Checks per truck (fixed in the freeze note)

- Stability across 20 refits on bootstrap resamples of the training fold: by rank correlation (Part A's planned measure), by cosine similarity, and by whether the top variable is the same.
- Model agreement (logistic against XGBoost) and method agreement (exact against LIME; TreeSHAP reported separately): by rank, cosine and top variable. Reported with the statement that neither indicated correctness on AI4I.
- Concentration (sum of squared weight shares) and the predicted probability.

## What will be reported (fixed list)

1. **Prediction:** out-of-fold AUC and average precision with bootstrap intervals, failures caught and false alarms, by model and feature set, and the share caught in each class 1 to 4. If a model's AUC is below 0.60, its explanations are still reported and flagged as explanations of a model with little signal. No comparison with the SCANIA challenge cost.
2. **The checks:** median and quartiles of each check by model and feature set.
3. **Three patterns from AI4I, tested here without ground truth:**
   - T1: stability by rank and stability by cosine are only weakly related (they rank the trucks differently).
   - T2: for XGBoost, concentration is negatively related to rank stability and positively to cosine stability.
   - T3: explanations of trucks given a higher predicted probability are more stable by cosine and by top variable.
   Each is a rank correlation with a 95% bootstrap interval. If a pattern does not reappear, that is reported.
4. **Better-supported explanations:** the share of trucks whose top variable is the same in every one of the 20 refits, and the share where it is the same in at least 80% of refit pairs; and among those, how often the other model and the other method name the same top variable.
5. **Age and stand-ins (descriptive):** the share of weight on age and the most frequent top variables in Set C and Set N; how often the two sets, and the two models, name the same top variable for the same truck. On AI4I models used a correlated reading as a stand-in for the one in the rule; in Set C every measurement can stand in for age.

Anything beyond this list is exploratory and labelled as such.

## Not done

No multi-class target, no time-series features, no neural network, no leaderboard score, no claim about which variables cause Component X to fail (the variables are anonymised and the mechanism is not public).

## Known limits, stated in advance

- 278 positives; intervals will be wide.
- One reading per truck; the providers chose where each truck's history was cut.
- Anonymised variables: results cannot be given an engineering interpretation.
- Claude does not have the raw SCANIA files. The reduced file was produced by Victor with the preparation notebook; Claude checked its internal consistency only.

## Checks made before writing this protocol (no SCANIA model was fitted)

- Descriptive: label counts per class and per fold (55 or 56 positives per fold); missing values (2.3% of trucks have at least one); no negative values; one truck with a zero histogram total; number of specification values; median age by class; the age gap that building labels from the training file would create.
- Tool: the shap library's interventional tree method works with XGBoost 3.4.1 when given the booster object, takes under a second for 60 rows with 200 columns, and reproduces the exact enumeration on AI4I.
