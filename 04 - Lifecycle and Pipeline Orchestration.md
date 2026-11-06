# 04 — Lifecycle and Pipeline Orchestration

## 4.1 Lifecycle dependency graph

```mermaid
flowchart TD
    A[Source and data] --> B[Phase 2: CI]
    B -->|Pass| C[Phase 3: CT]
    B -->|Fail| X[Stop]
    C -->|Candidate promoted| D[Phase 4: CD]
    C -->|No candidate / failure| N[CD skipped]
    D --> E[Registered model]
    E --> F[Phase 6: Monitoring]
    E --> G[Phase 7: Benchmarking]
```

Phase 1 establishes baseline infrastructure. Phases 2–4 implement individual lifecycle capabilities. Phase 5 combines CI, CT and CD in one orchestrated workflow. Phases 6–7 evaluate registered artifacts.

## 4.2 Gate semantics

| Gate | Condition | Consequence |
|---|---|---|
| CI data contract | Schema, target and finite-value checks pass | Continue |
| CI tests | Automated tests pass | Continue |
| CI quality | Accuracy ≥ 0.70 and ROC-AUC ≥ 0.75 | Candidate/report eligible |
| CT trigger | Aggregate feature drift or low baseline quality | Retrain |
| CT candidate | Accuracy ≥ 0.70 and improvement ≥ 0.02 | Promote candidate |
| CD provenance | Eligible source metadata | Continue |
| CD integrity | SHA-256 matches | Register version |
| Monitoring | PSI, performance and input checks | Healthy status or alert/rejection |

## 4.3 Why conditional training matters

Retraining after every source-code commit can waste compute and produce unnecessary model churn. Training should be triggered by a policy such as:
- new labelled data availability;
- a schedule;
- feature or prediction drift;
- performance degradation;
- a change in feature logic or training code;
- a domain event requiring a new model.

This project uses feature drift and baseline-performance degradation as explicit retraining signals.

## 4.4 Why same-run artifact handoff matters

Phase 5 uses outputs from the same orchestrated workflow execution. This binds the candidate to the CI/CT context that produced it and avoids accidentally selecting an unrelated candidate from a previous run.

## 4.5 Workflow trigger policy

The primary workflows are manually triggered with `workflow_dispatch`. This supports controlled experiments and avoids unrequested workflow execution on every push. Reusable workflow invocation can be used internally where defined.
