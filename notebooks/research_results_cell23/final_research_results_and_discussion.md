# Final Research Results and Discussion

## Study

Hybrid Edge-Cloud Credit Card Fraud Detection

## Independent Test Dataset

- Total transactions: 42,559
- Fraudulent transactions: 71
- Legitimate transactions: 42,488
- Fraud prevalence: 0.1668%

## Primary Model: Edge XGBoost

The selected Edge XGBoost model achieved:

- Precision: 0.8594
- Recall: 0.7746
- F1-score: 0.8148
- Accuracy: 0.9994
- True positives: 55
- False positives: 9
- False negatives: 16
- True negatives: 42479

The 95% stratified bootstrap confidence interval for the
Edge XGBoost F1-score was
[0.7377,
0.8824].

## Hybrid Model Comparison

The Edge + Cloud RF and Edge + RF AND IF configurations
both achieved an F1-score of 0.7971.

Neither hybrid policy recovered additional fraudulent
transactions on the independent test set.

Both introduced three additional false positives compared
with the edge-only classifier.

## Statistical Comparison

The paired F1-score difference between each hybrid
configuration and Edge XGBoost was
-0.0177.

The exact McNemar test yielded a p-value of
0.2500, providing insufficient evidence of a
statistically significant difference in paired
classification error rates at alpha = 0.05.

The result does not demonstrate equivalence between
the classifiers.

## Cloud Routing

The Edge + Cloud RF configuration routed
39 transactions
(0.0916%).

The Edge + RF AND IF configuration routed
17 transactions
(0.0399%).

Neither configuration recovered additional fraud.

## Deployment Interpretation

Selective routing produced low cloud-processing volumes.
However, the hybrid policies did not improve classification
performance under the frozen evaluation settings.

The available local batch timing estimates do not represent
measured end-to-end deployment latency.

## Research Limitations

- **Dataset representativeness:** Results reflect one historical, highly imbalanced credit-card transaction dataset. Generalization to other banks, payment channels and time periods has not been established.
- **Limited fraud examples:** Only 71 fraudulent transactions were present in the independent test split, resulting in uncertainty around recall and F1 estimates.
- **Validation-based model selection:** Model selection and decision thresholds were established using validation data. The test set was reserved for final evaluation.
- **Isolation Forest calibration:** The original IF percentile strategy used validation-relative anomaly-score ranks. The test implementation used a fixed validation reference distribution, which is an approximation to that earlier ranking procedure.
- **Limited cloud recovery:** Neither evaluated hybrid policy recovered additional fraud on the independent test set. Both increased false positives.
- **Statistical uncertainty:** The paired McNemar test was not statistically significant. The available evidence does not establish population-level superiority or equivalence of the compared configurations.
- **Deployment latency:** Computational workload was estimated using local batch inference timings. Network delays, cloud API latency, serialization, queueing and concurrent traffic were not measured.
- **Operational constraints:** The experiments used predefined routing and false-positive constraints. Real-world financial costs of missed fraud and false alerts were not directly quantified.

## Conclusion

Under the evaluated validation-selected policies, Edge
XGBoost achieved the highest observed independent test
F1-score and the lowest false-positive count.

Although the cloud models demonstrated complementary
capabilities during earlier validation analysis, those
capabilities did not translate into improved final hybrid
decisions on the independent test set.

The edge-only configuration is therefore preferred for
this experiment under the stated F1-score and
false-positive objectives.

Future work should investigate improved cloud-model
calibration, cost-sensitive decision strategies,
external validation and realistic edge-cloud deployment
measurements.

No additional threshold tuning was performed using the
independent test set.
