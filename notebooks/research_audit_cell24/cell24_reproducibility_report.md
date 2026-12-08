# Research Reproducibility and Methodology Audit

Generated: 2026-11-30T23:12:12.821726+00:00

## Audit Summary

| Status | Count |
|---|---:|
| PASS | 23 |
| FAIL | 0 |
| REVIEW | 4 |
| MANUAL | 5 |
| INCOMPLETE | 0 |

## Experimental Integrity

- No models were retrained in Cell 24.
- No thresholds were optimized in Cell 24.
- No new test predictions were generated.
- Published test confusion matrices were audited.
- Statistical results were checked for consistency.
- Exported research files were inventoried.

## Interpretation

The independent test results favor Edge XGBoost under the evaluated F1 objective.

Neither evaluated hybrid configuration recovered additional fraudulent transactions.

The audit checklist distinguishes automated verification from items requiring manual confirmation.

## Outstanding Checks

- **REVIEW – Split index overlap**: Index overlaps=[42559, 42559, 42559]. This does not prove data leakage if indices were reset independently.
- **REVIEW – Edge XGBoost identity**: Multiple model objects found: edge_model, edge_model_21
- **REVIEW – Cloud Random Forest identity**: Multiple model objects found: cloud_rf_model, rf_model_21
- **REVIEW – Cloud Isolation Forest identity**: Multiple model objects found: cloud_model, if_model_21
- **MANUAL – Scaler fitted exclusively on training data**: Inspect original preprocessing cell to confirm fit on training data only
- **MANUAL – No test-set threshold optimization**: Confirm thresholds were frozen before Cell 21
- **MANUAL – No test-set model selection**: Confirm the independent test was not used to select or modify policies
- **MANUAL – Isolation Forest percentile calibration**: Verify test percentiles use a fixed reference distribution, not test-set ranking
- **MANUAL – Hybrid routing thresholds frozen**: Verify exact RF and consensus policy thresholds against the validation-selection record