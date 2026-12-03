# Paper 2: AI4I analysis frozen (7 October 2026)

After Day 4 no further analysis is added to Part A (AI4I). Part B (SCANIA) applies what was learned and may not feed back into Part A. This note fixes what is reported where, and how it is worded. It follows an AI-assisted review of the Day 4 plan (7 October), whose main warning was against adding more measures.

## Where each analysis goes

Everything that was run is reported. Nothing is dropped because it was unhelpful. The split is between main text and supplement.

### Planned in the protocol: main text

| Analysis | Result |
|---|---|
| Correctness of explanations (attribution share; correct at 0.8 or more), by model, feature set, split and cause | XGBoost 38 to 58% correct; neural network 17 to 27%; logistic 2 to 14% |
| H1, stability by rank correlation (main measure) | Not supported: 3 positive, 5 unclear, 4 negative of 12 settings |
| H1, stability by cosine similarity (named second opinion) | Positive in 11 of 12 settings |
| H2, model agreement by rank | Not supported: 0 positive, 4 negative |
| H3, method agreement by rank | Not supported: 4 positive, 2 negative |
| Random against blocked folds | Reported throughout |
| Global check: sign change at published limits | Exact Shapley with ordinary reference rows: far from the limits. TreeSHAP: close |
| Global check: interaction values name the rule's pair | XGBoost 85%, 84%, 44% (heat, power, overstrain) |
| Caught against missed failures; boundary rows at 8.6 K; the nine no-cause failures | Reported |

### Sensitivity of the planned test: main text, one short paragraph and one table

Bar at 0.6, 0.7, 0.8, 0.9; 5, 10 or 20 refits; top-set match as the outcome. None changes a conclusion.

### Settled during implementation: Methods

Background of 100 training-fold rows; LIME defaults; 20 bootstrap refits with the same resamples for all models; fixed model settings; "caught" threshold; exact Shapley against LIME as method agreement; within-model testing. These were fixed in the code before the Day 3 run, and the first run's results are the ones reported, but the written record of them was made afterwards. The paper says "settled during implementation, before results were examined". It does not call them pre-registered.

### Exploratory, found after the planned test: one main-text subsection, clearly headed, plus supplement

Main text (they explain the planned results and would be misread without them):

1. Concentration of the explanation, and the five stability measures from "all readings count" to "large attributions count" (one figure). Wording: "We investigated whether explanation concentration could account for the discrepancy."
2. Largest-jump location of the limits and the balanced reference rows, as the explanation of the sign-change result.

Supplement only:

3. The model's predicted probability as an indicator.
4. Three measures of agreement between models and between methods.
5. "Top reading is one of the rule's readings" as a correctness measure.
6. Ranking within cause; pooled analysis shown as a warning.

Note: reporting results per cause was in the protocol. Ranking values within cause before testing was added afterwards.

## Fixed numbers

- Failures: 339. No recorded cause: 9 (not scored, never counted as incorrect).
- Scored failures: 330 in Set P; 324 in Set R, because 6 rows with several rules have all six readings in their reference set and any explanation scores 1 on them. This exclusion was decided after seeing results and the paper says so.
- Attribution share uses absolute attributions. Day 4 reuses the Day 3 scoring function and reproduces its percentages exactly.

## Fixed wording

- H1: "Under the prespecified rank-correlation measure, explanation stability was not positively associated with explanation correctness. Under the prespecified secondary cosine-similarity measure, a positive association was observed in 11 of 12 settings. Because cosine similarity was designated as a secondary check, this result is treated as supporting evidence and does not replace the primary analysis."
- Rules: "published label-generating rules", never "true cause".
- Overall: no single truth-free check reliably establishes that an explanation is correct; stability is highly sensitive to how similarity is measured; agreement between models or between explanation methods does not imply agreement with the rule.
- SCANIA: no explanation is called "correct" there. Use "more stable", "more concordant", "more concentrated", or "better supported by the checks".

## What Part B may use from Part A

Decided now, before any SCANIA model is fitted: the checks applied to SCANIA are stability by rank (planned measure), stability by cosine and by top reading (the ones that related to correctness on AI4I), model agreement and method agreement (reported, with the statement that they did not indicate correctness on AI4I), and concentration. The transfer from AI4I to SCANIA is an assumption and is stated as one.
