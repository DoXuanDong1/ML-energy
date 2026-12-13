# Preliminary model results – Renewable Electricity Forecasting Dataset v2

## What was tested
- Dataset v2 built from Ember annual electricity data plus existing country-year panel.
- M0 aggregate baseline features vs M1 capacity-only technology block.
- Models: Ridge, Random Forest, XGBoost, LightGBM.
- Rolling-origin pooled country panel, expanding training window.
- Main strict-lag design uses predictors through T-1 and only training labels with target_year <= T-1.
- Primary outcome is log1p renewable generation growth measured from the latest observable generation to target year.
- Two-way cluster bootstrap resampling countries and forecast-origin years; 5,000 replicates for conservative-lag comparisons; Holm correction across six model×horizon comparisons.
- SHAP is computed on final-origin Random Forest models (not a pooled average).

## Important limitations
- No GloFAS hydrology feature or historical GEM project-pipeline feature is present in Dataset v2. H2/H3 are not tested.
- Annual publication vintages are not fully archived; the conservative one-year lag is used as a timing sensitivity.
- Hyperparameters are fixed preliminary settings; Optuna/nested tuning is not performed.
- Temporal evaluation is for known countries over future years; no leave-country-out generalization test yet.
- The result is exploratory and not yet a submission-ready Q3 evidence package.
