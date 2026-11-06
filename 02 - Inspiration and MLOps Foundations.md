# 02 — Inspiration and MLOps Foundations

## 2.1 Primary inspiration: Google's MLOps whitepaper

The central conceptual inspiration is Google's whitepaper:

**MLOps: Continuous delivery and automation pipelines in machine learning**  
https://cloud.google.com/architecture/mlops-continuous-delivery-and-automation-pipelines-in-machine-learning

The whitepaper describes how ML systems differ from traditional software systems and motivates automation across data validation, model training, model validation, deployment and monitoring. It explains an MLOps maturity progression, including manual ML workflows, automated training pipelines and CI/CD automation around pipeline components and model delivery.

This project adopts the whitepaper's lifecycle thinking, especially:
- separating experimentation from repeatable pipeline execution;
- validating data and models, not only application code;
- automating retraining decisions and model delivery;
- treating monitoring and feedback as part of the lifecycle;
- retaining reproducibility and traceability across pipeline stages.

**Important distinction:** this project is inspired by the whitepaper; it is not Google's reference implementation, does not use Google Cloud Vertex AI, and does not claim to reproduce Google's internal infrastructure.

## 2.2 Traditional software CI/CD versus ML CI/CT/CD

| Concern | Traditional software | Machine learning |
|---|---|---|
| Main versioned input | Source code | Code, data, features, configuration, model |
| Tests | Unit/integration/system | Those tests plus data, transformation and model tests |
| Build output | Application/package | Pipeline artifacts, model and metadata |
| Release gate | Software correctness | Software correctness plus model/data acceptance |
| Runtime monitoring | Errors, latency, availability | Those signals plus drift, quality and feedback |
| Change trigger | Code/dependency change | Code, data, labels, drift, performance or schedule |

CI, CT and CD should not be collapsed into one concept:
- **CI** establishes that code and data changes satisfy contracts.
- **CT** decides whether training should run and whether a candidate is acceptable.
- **CD** packages and releases an accepted model version.

## 2.3 MLOps maturity as a useful mental model

A manual workflow may begin with notebook-driven experimentation and manual model deployment. A more mature system makes training reproducible and pipeline-driven. A higher degree of automation connects code integration, pipeline execution, model validation, delivery and monitoring.

This repository demonstrates selected engineering mechanisms associated with automated MLOps. It should not be assigned a formal maturity level solely because it has CI workflows: maturity also depends on data governance, deployment, monitoring, operational controls and organizational practice.

## 2.4 Data and model validation

ML validation extends beyond software tests:
- schema and type checks;
- missing/non-finite values;
- feature count and order;
- target domain and label quality;
- train/validation/test separation;
- preprocessing leakage;
- baseline and candidate metrics;
- model signature and inference compatibility;
- drift and subgroup behaviour where appropriate.

## 2.5 Feedback loop

A deployed model generates predictions. Outcomes may arrive later. Monitoring compares input and prediction distributions and, when labels mature, measures actual predictive quality. The result can trigger investigation, data repair, retraining or rollback.

The current laboratory simulates this feedback loop with generated evaluation windows; it does not ingest live production traffic.
