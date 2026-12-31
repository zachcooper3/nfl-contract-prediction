# NFL WR Contract-Extension Prediction

## Objective

Build a reproducible, statistically sound machine learning pipeline that predicts whether a drafted NFL wide receiver will receive a contract extension from his original drafting team before his rookie contract expires.

## Current status: Phase 1, data discovery

1. Load draft picks, players, contracts, combine, and player statistics.
2. Inspect schemas, data types, IDs, and coverage.
3. Identify drafted WRs.
4. Determine whether contract history supports reliable target reconstruction.

All four steps are in `load_nfl_data.ipynb`. Contract history supports the target for draft classes from 2011 on, if unclear cases are reviewed by hand. Final labels have not been built.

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

**Not decided yet:** draft cohort, implementation roadmap, and modeling choices.

## Extension rules

What matters is when a player signed, not how much he was paid.

- Re-signing with the original team counts if it was signed before the rookie contract expired. Use the date signed, not the date agreed.
- A rookie contract with the status `Terminated` means no extension. `Expired` does not: it includes players who re-signed days before expiration.
- An extension that follows another deal does not count, but the earlier deal can if it meets the first rule.
- Franchise tags do not count, and neither do long-term deals that follow one.
- Signing dates for unclear cases are in `data/contract_reviews.csv`. Leave Noah Brown (2017) out of training because his signing time is unknown.

## Data notes (checked 2026-12-28)

- `(season, pick)` uniquely identifies a draft pick. `gsis_id` is the main ID for joins, but 44 WRs drafted since 2000 have none, nearly all from before 2010.
- Contract history was found for about 20% of WRs drafted 2000-2009, most of the 2010 class, and every WR drafted 2011 or later.
- Contracts record a signing year but no date, so a deal signed in the year a rookie contract expires could fall before or after expiration. An `Extension` can also follow another deal instead of extending the rookie contract.
- For the 2011-2021 classes (the only ones with every outcome final), 353 WRs include 35 clear extensions and 18 cases that need review.
- WR targets are almost entirely missing for 2003-2008, and air yards are incomplete before 2009. The low values are not real zeros.
- ID types and team names differ between tables (`otc_id` is text in players but an integer in contracts; `GNB` vs. `Packers`). Align them before joining or comparing.

## Working conventions

- Use the project environment in `venv/`. Load data with `nflreadpy`.
- Use Polars first; convert to pandas only when a library or display needs it.
- Write readable code with descriptive names. Comments should explain why, not restate the code.
