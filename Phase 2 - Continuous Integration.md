# Phase 2 — Continuous Integration

## Objective

Make code and data changes pass explicit checks before they are eligible for downstream ML lifecycle stages.

## Technical controls

### Data contracts
- Verify expected schema and feature count.
- Reject missing or non-finite feature values.
- Validate target presence and allowed target values.
- Reject malformed feature shapes or incompatible columns.

### Preprocessing isolation
The scaler is fitted only on the training partition. Validation/test data is transformed using the already-fitted scaler. Fitting preprocessing on all data would leak information from evaluation samples into training.

### Model-quality gate
The configured baseline gate requires:
- accuracy ≥ 0.70;
- ROC-AUC ≥ 0.75.

A passing test suite is not sufficient if the candidate fails the model-quality gate.

### Controlled negative tests
The phase exercises invalid schema, missing/non-finite data, invalid target values and forced quality-gate failure. A correct pipeline should fail clearly and avoid publishing a candidate after a failed gate.

## Hosted validation

Run `42163777779`, commit `c4660a8f020d1cac75f1fa61ff961b138033a807`:
- 11/11 tests passed.
- Accuracy 0.7776.
- ROC-AUC 0.86175.
- Four CI report/candidate files uploaded.
- Python 3.11.18 on Ubuntu hosted runner.

A nonfatal Node.js 20 deprecation warning was observed; it did not invalidate the run.

## Why ML CI differs from ordinary CI

ML CI must test the data and model contract as well as source code. A codebase can compile while the feature schema changes, target labels become invalid, preprocessing leaks information or model quality drops below an acceptance threshold.
