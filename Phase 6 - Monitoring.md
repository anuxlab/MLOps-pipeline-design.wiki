# Phase 6 — Monitoring and Reliability

## Objective

Evaluate the registered model and current input batch for contract violations, feature drift, prediction drift and model-quality degradation.

## Monitoring dimensions

### Input contract
Validate that the incoming feature matrix has the expected shape, feature order and finite values. Invalid input is rejected before inference.

### Feature drift
Use per-feature KS tests to compare current input features with the monitoring reference. Aggregate drift is used as a signal, not as proof of performance loss.

### Prediction drift with PSI
Population Stability Index compares binned distributions:

\[
PSI=\sum_{i=1}^{k}(A_i-E_i)\ln\left(\frac{A_i}{E_i}\right)
\]

where \(A_i\) and \(E_i\) are current and expected proportions in bin \(i\). The configured alert threshold is PSI ≥ 0.20.

PSI is a distribution-change indicator. It does not establish that accuracy has fallen.

### Performance monitoring
When labels are available, calculate accuracy and ROC-AUC. The configured accuracy alert threshold is < 0.65. Real systems must account for label delay, label maturity and evaluation windows.

### Model integrity
Verify the model checksum before inference to ensure the monitored model is the expected registered artifact.

## Scenarios and hosted results

The normal scenario was independently validated in run `42178707720`:
- Discovered Phase 5 run `42176888963`.
- Registry artifact `phase5-registry-42176888963-1`, artifact ID `13482679410`.
- Model version `v20261106T065115Z-ab43dbfe`, environment `dev`.
- 1,000 samples, 20 features.
- Zero drifted features.
- PSI 0.007537.
- Accuracy 0.773; ROC-AUC 0.870251.
- Zero alerts; healthy status.
- Monitoring artifact ID `13484152722`.

The remaining monitoring scenarios were hosted-tested in Phase 7:
- prediction drift: PSI 0.218046; alert;
- quality degradation: accuracy 0.227 and ROC-AUC 0.129749; alert, despite PSI 0.007537;
- invalid input: rejected before inference.

## Reference-data construction

The monitoring reference reconstructs the relevant CT data-generation process to avoid a false-positive baseline drift signal caused by comparing incompatible synthetic distributions.

## Operational caveat

The current implementation is an evaluation-data simulation. Production monitoring requires real serving telemetry, durable storage, alert routing, delayed-label joins, operational ownership and incident procedures.
