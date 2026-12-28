# nfl-contract-prediction

## Objective

Build a reproducible, statistically sound machine learning pipeline that predicts whether a drafted NFL wide receiver will receive a contract extension from his original drafting team before his rookie contract expires.

## Pipeline overview

1. **Problem definition:** population, prediction checkpoints, target, and eligibility.
2. **Data acquisition:** draft, combine, statistics, and contract history.
3. **Exploratory data analysis:** distributions, relationships, missingness, and coverage.
4. **Target construction:** identify original-team extensions and label each player.
5. **Feature engineering:** player-season snapshots, career-to-date, efficiency, and development features.
6. **Dataset construction:** one consistent dataset without temporal or player-level leakage.
7. **Model development:** baselines, candidate algorithms, and tuning.
8. **Evaluation and interpretation:** performance, calibration, and feature importance.
9. **Results and conclusions:** compare checkpoints, explain key factors, and document limitations.

`recommendations.docx` has recommendations and extra insight for these steps. It is not a finalized design, so ask before treating its suggestions as decisions.
