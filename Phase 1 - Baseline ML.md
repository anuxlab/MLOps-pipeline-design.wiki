# Phase 1 — Baseline ML Infrastructure

## Objective

Create the smallest reproducible ML training path that later phases can validate, retrain, register and monitor.

## Technical workflow

1. Generate or load the controlled binary-classification dataset.
2. Separate features and target.
3. Fit the preprocessing/model pipeline on the training partition.
4. Evaluate on a held-out partition.
5. Serialize the trained model.
6. Write metrics, metadata and resource measurements.
7. Upload the outputs as a GitHub Actions artifact.

## Metrics

For binary classification:
- Accuracy: \((TP+TN)/(TP+TN+FP+FN)\)
- Precision: \(TP/(TP+FP)\)
- Recall: \(TP/(TP+FN)\)
- F1: \(2PR/(P+R)\)
- ROC-AUC: area under the ROC curve across classification thresholds.

Accuracy alone can hide class imbalance. Precision and recall expose different error trade-offs; F1 combines them; ROC-AUC measures ranking discrimination rather than one fixed threshold.

## Hosted validation

Run `42162795127`; artifact ID `13477691253`.

| Metric | Observed |
|---|---:|
| Accuracy | 0.7776 |
| Precision | 0.7729 |
| Recall | 0.7853 |
| F1 | 0.7790 |
| ROC-AUC | 0.8618 |
| Peak RSS | 180,400,128 bytes |
| Training-section wall time | 0.015854 s |

The training-section wall time is not the full workflow duration.

## Why this phase matters

The baseline provides a reference point for later quality gates and retraining decisions. Without a reproducible baseline and retained metrics, later changes cannot be compared meaningfully.
