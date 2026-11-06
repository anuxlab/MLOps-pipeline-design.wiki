# Test Catalogue

## Phase 1 — Baseline

| Test | Expected behaviour |
|---|---|
| Baseline training | Fit model and persist model, metrics, metadata and resource profile |

## Phase 2 — CI

| Test | Expected behaviour |
|---|---|
| Valid data contract | Pass schema, row count, target and finite-value checks |
| Invalid feature shape/count | Reject malformed input |
| Missing/non-finite values | Reject NaN/Inf |
| Invalid target values | Reject target contract violation |
| Preprocessing isolation | Fit scaler on training data only |
| Model quality | Require accuracy ≥ 0.70 and ROC-AUC ≥ 0.75 |
| Forced quality failure | Do not publish candidate |

## Phase 3 — CT

| Test | Expected behaviour |
|---|---|
| Stable window | No drift trigger; no retraining |
| Covariate shift | Detect aggregate feature drift and retrain |
| Concept drift | Feature marginals may remain stable; low baseline performance triggers retraining |
| Corrupted data | Validation fails; training does not start |

## Phase 4 — CD

| Test | Expected behaviour |
|---|---|
| Candidate provenance | Validate source run/manifest |
| Model integrity | SHA-256 matches manifest |
| Registry versioning | Create version and update selected environment pointer |

## Phase 5 — Orchestration

| Test | Expected behaviour |
|---|---|
| CI failure dependency | CT/CD do not proceed |
| CT failure dependency | CD does not proceed |
| No promoted candidate | CD is skipped |

## Phases 6–7 — Monitoring and benchmark

| Test | Expected behaviour |
|---|---|
| Normal monitoring | Healthy; PSI below threshold; acceptable quality |
| Prediction drift | PSI ≥ 0.20 creates alert |
| Quality degradation | Accuracy < 0.65 creates alert even if PSI is stable |
| Invalid input | Reject before inference |
| Checksum mismatch | Reject altered/untrusted model artifact |
| Expected failure accounting | Negative tests count as met expectations |
| Artifact publication | Upload JSON report and CSV summary |

## Recommended additional production tests

Duplicate records, stale timestamps, out-of-range values, categorical cardinality changes, schema evolution, training-serving parity, class imbalance, calibration, subgroup metrics, fairness constraints, adversarial inputs, corrupted model files, dependency vulnerabilities, endpoint health, latency/throughput, autoscaling, rollback, concurrency conflicts, partial artifact upload, and delayed-label joins.
