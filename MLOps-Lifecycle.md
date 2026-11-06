# MLOps Lifecycle: CI, CT and CD

## Concepts

- **Continuous Integration (CI):** validate code and data changes through automated tests and quality checks.
- **Continuous Training (CT):** decide whether retraining is needed, train when appropriate and validate the candidate.
- **Continuous Delivery (CD):** package, validate, register and prepare an approved model version for release.

A successful software test does not imply retraining is needed; successful training does not automatically authorize deployment.

## Lifecycle gates

```mermaid
flowchart TD
    A[Code and data] --> B[CI: tests and contracts]
    B -->|Pass| C[CT: drift and performance decision]
    B -->|Fail| X[Stop]
    C -->|No candidate| N[No promotion]
    C -->|Candidate passes gates| D[CD: provenance and checksum]
    C -->|Training or quality failure| Y[Stop promotion]
    D -->|Valid| E[Register version]
    D -->|Invalid| Z[Reject artifact]
```

## Gate semantics

| Gate | Purpose |
|---|---|
| Schema/finite-value validation | Reject malformed inputs |
| Automated tests | Detect implementation regressions |
| CI quality gate | Require minimum baseline performance |
| CT trigger | Retrain when drift or low baseline quality justifies it |
| CT candidate gate | Require minimum candidate quality and improvement |
| CD provenance gate | Confirm eligible source run |
| CD checksum gate | Detect artifact mismatch |
| Monitoring thresholds | Alert on drift or quality degradation |

## Standalone and integrated execution

Phases 1–4 have standalone workflows. Phase 5 integrates CI → CT → CD. Phases 6–7 consume registered artifacts. Primary workflows are manually triggered; automatic push-triggered execution is intentionally not used.
