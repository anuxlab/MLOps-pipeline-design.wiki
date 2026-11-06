# MLOps Pipeline Design

**An end-to-end, research-oriented MLOps lifecycle implemented with Python and GitHub Actions.**

This repository is inspired by Google's whitepaper, **“MLOps: Continuous delivery and automation pipelines in machine learning”**. The whitepaper provides the conceptual foundation for treating ML as a continuously operated system rather than a one-time model-training exercise. This project translates those ideas into a staged, testable laboratory using GitHub Actions hosted runners and controlled synthetic data.

> **Scope and accuracy note:** The project demonstrates lifecycle engineering and evidence handling. Its model registry and delivery stages are filesystem-based simulations; it does not deploy a live cloud endpoint or claim production readiness.

## What this project demonstrates

- CI for source code, data contracts, preprocessing and model-quality checks.
- CT decisions driven by feature drift and baseline performance.
- CD with candidate discovery, provenance validation, SHA-256 checks and versioned registry state.
- Conditional CI → CT → CD orchestration.
- Monitoring for feature drift, prediction drift, quality degradation and invalid inputs.
- Scenario-based benchmarking with machine-readable evidence.

## Seven implementation phases

| Phase | Focus | GitHub validation |
|---|---|---:|
| 1 | Baseline ML infrastructure | `42162795127` |
| 2 | Continuous Integration | `42163777779` |
| 3 | Continuous Training | `42175857188` |
| 4 | Continuous Delivery | `42175951737` |
| 5 | Integrated orchestration | `42176888963` |
| 6 | Monitoring and reliability | `42178707720` |
| 7 | Benchmarking and experiments | `42180186664` |

## Recommended reading path

1. [[01 - Project Overview]]
2. [[02 - Inspiration and MLOps Foundations]]
3. [[03 - Architecture and Design]]
4. [[04 - Lifecycle and Pipeline Orchestration]]
5. [[Phase 1 - Baseline ML]]
6. [[Phase 2 - Continuous Integration]]
7. [[Phase 3 - Continuous Training]]
8. [[Phase 4 - Continuous Delivery]]
9. [[Phase 5 - Integrated Orchestration]]
10. [[Phase 6 - Monitoring]]
11. [[Phase 7 - Benchmarking]]
12. [[Experiments, Results and Evidence]]
13. [[Platform Comparison]]
14. [[Production Use Cases and Release Patterns]]
15. [[Limitations, Threats to Validity and Roadmap]]
16. [[Technical FAQ]]
17. [[Test Catalogue]]

## Project repository

[anuxlab/MLOps-pipeline-design](https://github.com/anuxlab/MLOps-pipeline-design)

The companion report is linked from [[Research Report and References]]. The Wiki is the navigable project handbook; the report is the deeper academic/technical companion.
