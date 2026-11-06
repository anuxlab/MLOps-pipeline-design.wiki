# MLOps Pipeline Design

A research-oriented implementation of an end-to-end MLOps lifecycle using **GitHub Actions hosted runners** and controlled synthetic data.

The project demonstrates baseline ML development, continuous integration (CI), continuous training (CT), continuous delivery (CD), orchestration, monitoring and benchmarking.

> **Scope:** The registry and delivery stages are filesystem-based simulations. This project demonstrates lifecycle mechanics and evidence handling; it is not a live cloud deployment.

## At a glance

| Dimension | Implementation |
|---|---|
| Lifecycle reference | Google Cloud MLOps / CI–CT–CD concepts |
| Execution | GitHub Actions hosted Ubuntu runners |
| Data | Controlled synthetic binary-classification data |
| Stages | 7 |
| Registry | Versioned filesystem registry and environment pointers |
| Monitoring | Feature drift, prediction drift, performance and input checks |
| Experiments | Scenario matrix with machine-readable reports |
| Cloud credentials | Not required for the demonstrated workflow |

## Start here

1. [[Project Overview]] — motivation, objectives and scope.
2. [[Architecture]] — components and end-to-end data flow.
3. [[MLOps Lifecycle]] — how the seven phases fit together.
4. [[Phase Guides]] — implementation and validation details.
5. [[Experiments and Results]] — measured GitHub Actions evidence.
6. [[Reproducing the Experiments]] — how to run the workflows.
7. [[Limitations and Roadmap]] — current boundaries and future work.

## Lifecycle overview

```mermaid
flowchart TD
    A[Phase 1: Baseline ML] --> B[Phase 2: CI]
    B --> C[Phase 3: Continuous Training]
    C --> D[Phase 4: Continuous Delivery]
    B --> E[Phase 5: Integrated Orchestration]
    C --> E
    D --> E
    E --> F[Phase 6: Monitoring]
    F --> G[Phase 7: Benchmarking]
```

## Validated project snapshot

| Phase | GitHub Actions run | Result |
|---|---:|---|
| 1 — Baseline | `42162795127` | Accuracy 0.7776; ROC-AUC 0.8618 |
| 2 — CI | `42163777779` | 11/11 tests passed |
| 3 — CT | `42175857188` | Covariate-shift candidate promoted |
| 4 — CD | `42175951737` | Registry version created; checksum verified |
| 5 — Orchestration | `42176888963` | CI → CT → CD completed |
| 6 — Monitoring | `42178707720` | Normal scenario healthy; no alerts |
| 7 — Benchmarking | `42180186664` | 9/9 experiment expectations met |

See [[Experiments and Results]] for details and caveats.

## Design principles

- Reproducibility: workflows are manually triggered and scenarios are explicit.
- Gating: failed tests, data checks or quality gates block downstream promotion.
- Provenance: model candidates carry source-run metadata and SHA-256 checksums.
- Evidence first: validation claims are tied to workflow logs and artifacts.
- Honest scope: simulated registry/deployment is not represented as production cloud infrastructure.

**Source:** [anuxlab/MLOps-pipeline-design](https://github.com/anuxlab/MLOps-pipeline-design)

See [[Documentation and References]] for the companion research report.
