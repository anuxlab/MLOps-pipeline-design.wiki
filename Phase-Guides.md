# Phase Guides

## Phase 1 — Baseline ML infrastructure

Establishes synthetic binary-classification training, serialization, metrics and resource profiling.

Hosted run `42162795127`:

| Metric | Result |
|---|---:|
| Accuracy | 0.7776 |
| Precision | 0.7729 |
| Recall | 0.7853 |
| F1 | 0.7790 |
| ROC-AUC | 0.8618 |
| Peak RSS | 180,400,128 bytes |

Training-section wall time was approximately 0.015854 seconds; this is not total workflow duration.

## Phase 2 — Continuous Integration

Implements schema/target validation, missing and non-finite checks, feature validation, train-only scaler fitting, tests, quality gates and controlled failures.

Hosted run `42163777779`: 11/11 tests passed; accuracy 0.7776; ROC-AUC 0.86175; four CI report/candidate files uploaded.

## Phase 3 — Continuous Training

Uses disjoint reference/current synthetic windows, per-feature KS tests, aggregate drift threshold, baseline-performance trigger, candidate gates and stable/covariate-shift/concept-drift/corrupted-data scenarios. Configuration includes α = 0.01, aggregate drift trigger 30%, minimum candidate accuracy 0.70 and minimum improvement 0.02.

Hosted covariate-shift run `42175857188`: 10/20 features drifted (50%); baseline accuracy 0.7307; candidate accuracy 0.7653; candidate ROC-AUC 0.8500; candidate promoted.

Concept drift can trigger retraining through degraded baseline performance even if feature KS tests do not flag feature-distribution drift.

## Phase 4 — Continuous Delivery

Implements filesystem registry, versioned artifacts, dev/staging/prod pointers, provenance checks, SHA-256 verification and automatic Phase 3 candidate discovery.

Hosted run `42175951737`: 33 tests passed; discovered Phase 3 run `42175857188`; registered version `v20261106T064109Z-fabb90fb`; dev pointer updated; model SHA-256 `5ef0716ea4de7c1d477ac14dbdfd0aedd94cf0c443497aafce7ed3f69e0ff3ad`; registry artifact ID `13482543311`.

This is a simulated filesystem registry, not a managed cloud registry.

## Phase 5 — Integrated orchestration

Integrates CI → CT → CD with same-run artifact handoff and failure propagation. Standalone workflows remain available.

Hosted run `42176888963`: CI accuracy 0.7776 / ROC-AUC 0.8617; CT covariate shift 10/20 drifted; baseline accuracy 0.7307; candidate accuracy 0.7653; improvement 3.47 percentage points; candidate F1 0.7702 / ROC-AUC 0.8500; registered version `v20261106T065115Z-ab43dbfe`. Candidate and registry model SHA-256 matched: `6c2b0e0b7bbbd7b28fa30662364c018f54da65b98e984445530aada10166d4db`.

## Phase 6 — Monitoring and reliability

Implements KS feature-drift tests, PSI prediction-drift threshold 0.20, accuracy alert threshold 0.65, input contracts, checksum verification and JSON alert simulation.

Hosted normal run `42178707720`: 1,000 samples, 20 features, zero drifted features, PSI 0.007537, accuracy 0.773, ROC-AUC 0.870251, zero alerts; status healthy.

The monitoring reference reconstructs the relevant CT data-generation process to avoid a false-positive baseline drift signal.

## Phase 7 — Benchmarking and experiments

Runs CI, CT stable/covariate-shift/concept-drift, monitoring normal/prediction-drift/quality-degradation and optional negative tests for corrupted CT data and invalid monitoring input.

Hosted run `42180186664`: 37 tests passed; 9 experiments; 9/9 expectations met; benchmark artifact ID `13485315544`.
