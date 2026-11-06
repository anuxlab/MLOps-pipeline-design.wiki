# 01 — Project Overview

## 1.1 Motivation

A machine-learning model that performs well in a notebook is not automatically a reliable ML product. Real-world ML systems must manage changing data, evolving code, retraining decisions, model versioning, deployment, feedback and operational monitoring.

A conventional software pipeline often validates source code and packages a deterministic application. An ML pipeline must additionally validate data, transformations, labels, model behaviour and the relationship between training and serving environments. A model can fail even when its source code has not changed: input distributions can shift, labels can arrive late, upstream schemas can evolve, or the relationship between features and outcomes can change.

This project explores these concerns through an executable, staged MLOps lifecycle.

## 1.2 Objectives

1. Translate the CI/CT/CD concepts in Google's MLOps whitepaper into concrete workflow stages.
2. Demonstrate data validation and model-quality gates.
3. Make retraining conditional rather than automatic after every code change.
4. Preserve candidate provenance and verify artifact integrity.
5. Orchestrate stages with explicit failure dependencies.
6. Detect multiple kinds of model/input degradation.
7. Build a reproducible experiment record using GitHub Actions artifacts.

## 1.3 Problem formulation

The laboratory uses a controlled binary-classification problem. Let the feature vector be \(X \in \mathbb{R}^{d}\), with \(d=20\) features in the monitored scenarios, and target \(Y \in \{0,1\}\). The pipeline learns a predictor:

\[
\hat{f}: \mathbb{R}^{d} \rightarrow [0,1]
\]

and evaluates thresholded predictions using classification metrics. The synthetic setup is intentionally small enough to run on hosted CI infrastructure while still enabling controlled drift and failure scenarios.

## 1.4 Scope

**Included:** Python training/evaluation code, schema contracts, drift tests, model gates, workflow orchestration, filesystem registry, provenance/checksum validation, monitoring reports and scenario benchmarks.

**Not included:** production serving, durable cloud registry, real-time telemetry, customer data, production security governance, or a claim that synthetic results generalize to real applications.

## 1.5 Why GitHub Actions?

GitHub Actions provides a readily accessible automation environment with workflow definitions, hosted runners, job dependencies, logs and artifact upload/download. It is useful for demonstrating the control flow and reproducibility of an ML lifecycle without requiring cloud-specific credentials.

It is not a substitute for persistent training infrastructure, a production scheduler, a managed registry or a model-serving platform.
