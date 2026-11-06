# Architecture

## High-level architecture

```mermaid
flowchart LR
    subgraph Repo[GitHub repository]
      W[Workflow definitions]
      S[Python source and CLI]
      C[Configuration]
      T[Automated tests]
    end
    subgraph Runner[GitHub-hosted runner]
      D[Generate and validate data]
      M[Train and evaluate]
      R[Reports and model artifacts]
      G[Filesystem model registry]
      O[Monitoring and benchmarks]
    end
    W --> D
    S --> D
    C --> D
    T --> W
    D --> M --> R --> G --> O
```

## Logical components

| Component | Responsibility |
|---|---|
| Data validation | Schema, target, finite-value and feature contracts |
| Training/evaluation | Fit preprocessing and estimator; compute metrics |
| Drift analysis | Compare reference and current feature distributions |
| CT controller | Decide whether retraining is justified and candidate qualifies |
| Registry | Store versioned artifacts and environment pointers |
| Provenance checks | Verify source metadata and SHA-256 integrity |
| Monitoring | Evaluate input validity, feature drift, prediction drift and quality |
| Benchmark runner | Execute scenario matrix and record outcomes |
| GitHub Actions | Repeatable execution and artifact handoff |

## Artifact flow

1. CI validates code, data contracts and baseline quality.
2. CT consumes controlled reference/current data and may produce a candidate.
3. The candidate is uploaded as a workflow artifact.
4. CD discovers an eligible candidate, validates provenance/checksum and registers a version.
5. Monitoring and benchmarking evaluate the selected registered model.

Phase 5 integrates CI → CT → CD with same-run artifact handoff.

## Provenance and integrity

The delivery stage records source workflow/run context and computes SHA-256 for the model artifact. A checksum establishes byte-level integrity; it does not prove model quality, fairness, safety or suitability.

## Execution model

GitHub-hosted runners are ephemeral. Local filesystem state should not be assumed to persist between jobs or runs. The current registry is a filesystem simulation packaged as a workflow artifact. Production systems normally require durable storage and a managed registry or equivalent service.
