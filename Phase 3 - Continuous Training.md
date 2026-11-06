# Phase 3 — Continuous Training

## Objective

Decide whether retraining is warranted, train a candidate when triggered and promote it only when it satisfies explicit acceptance criteria.

## Reference and current windows

The implementation creates disjoint synthetic reference and current data windows. Drift analysis compares feature distributions between these windows.

## Feature drift using the Kolmogorov–Smirnov test

For a feature \(X_j\), the two-sample KS statistic is:

\[
D_{n,m}=\sup_x |F_{n}(x)-G_{m}(x)|
\]

where \(F_n\) and \(G_m\) are empirical cumulative distribution functions from reference and current samples. The test evaluates the null hypothesis that the samples come from the same continuous distribution.

The implementation uses significance level \(\alpha=0.01\), then aggregates per-feature drift decisions. Retraining is triggered when at least 30% of features are flagged. This aggregate rule reduces sensitivity to isolated feature alerts, but production thresholds should account for multiple testing, sample size, feature importance and operational cost.

A KS p-value is not a measure of business impact and does not prove causality.

## Covariate shift and concept drift

- **Covariate shift:** \(P(X)\) changes while \(P(Y\mid X)\) is assumed stable.
- **Concept drift:** the relationship \(P(Y\mid X)\) changes.

Feature-only tests can identify changes in input distributions, but they cannot reliably establish a change in the target relationship without labels or a suitable proxy.

The concept-drift scenario therefore demonstrates a second trigger: baseline model performance can degrade even when feature marginals remain statistically similar.

## Retraining and promotion policy

Retraining is triggered by aggregate feature drift or low baseline accuracy. Candidate acceptance requires:
- accuracy ≥ 0.70;
- improvement ≥ 0.02 over the baseline.

A candidate can train successfully and still fail promotion. This separation prevents training completion from being mistaken for model acceptance.

## Scenarios

| Scenario | Expected behaviour |
|---|---|
| Stable | No drift trigger; no retraining |
| Covariate shift | Feature drift detected; retrain |
| Concept drift | Feature marginals may remain stable; low performance triggers retraining |
| Corrupted data | Reject before training |

## Hosted validation

Run `42175857188`; artifact ID `13482578103`:
- Scenario: covariate shift.
- 10/20 features drifted (50%).
- Baseline accuracy: 0.7307.
- Candidate accuracy: 0.7653.
- Candidate ROC-AUC: 0.8500.
- Candidate promoted.

## Interpretation

This experiment demonstrates the control path, not a universal drift detector. The statistical thresholds and trigger logic must be calibrated to the data-generating process and application.
