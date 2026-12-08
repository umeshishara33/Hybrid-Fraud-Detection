# Cell 26 – Methodology Evidence and Final Research Audit

## Primary research result

- Primary model: Edge XGBoost
- Frozen threshold: 0.933349072933197
- Independent test F1: 0.814815
- Hybrid additional fraud detected: 0
- Additional false positives: 3 per tested hybrid policy

## Audit status

- PASS: 11
- FAIL: 0
- REVIEW: 0
- MANUAL: 7
- NOT VERIFIED: 0

## Outstanding verification items

### Original transaction ID separation
- Status: MANUAL
- Evidence: Exact feature-label hashes do not prove source row identity.
- Action: Inspect original split-generation code or preserved original row IDs.

### Scaler fitted exclusively on training data
- Status: MANUAL
- Evidence: Fitted scaler objects cannot establish fitting chronology.
- Action: Inspect original preprocessing code and confirm fit on training only.

### Identical transformation procedure
- Status: MANUAL
- Evidence: Matching feature columns do not prove identical preprocessing.
- Action: Inspect original transform calls for validation and test.

### Edge threshold selected before test evaluation
- Status: MANUAL
- Evidence: Current numerical value cannot prove historical selection chronology.
- Action: Review notebook execution history or version-control commits.

### Hybrid routing and decision policies frozen
- Status: MANUAL
- Evidence: Runtime variables alone cannot prove pre-test policy selection.
- Action: Compare Cell 19/20 selected policies with Cell 21 evaluation code.

### Fixed-reference test percentile calibration
- Status: MANUAL
- Evidence: Percentile array availability does not establish calibration source.
- Action: Inspect Cell 21 and verify that test scores use a fixed training/reference distribution rather than test-relative ranks.

### Prediction-level provenance
- Status: MANUAL
- Evidence: Published confusion matrices alone cannot establish prediction provenance.
- Action: Verify saved Cell 21 predictions against the published confusion matrices.

## Research integrity statement

This cell performed read-only inspection of existing runtime objects and previously reported results.

It did not retrain models, optimize decision thresholds, or generate new test predictions.

Checks requiring historical or source-code evidence remain unverified until that evidence is reviewed.
