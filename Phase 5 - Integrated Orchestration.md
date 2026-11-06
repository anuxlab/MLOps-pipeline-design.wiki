# Phase 5 — Integrated CI–CT–CD Orchestration

## Objective

Run CI, CT and CD as a coordinated lifecycle with explicit job dependencies and same-run artifact handoff.

## Orchestration logic

```mermaid
flowchart TD
    A[Start manual workflow] --> B[CI job]
    B -->|Success| C[CT job]
    B -->|Failure| X[Stop: CT and CD blocked]
    C -->|Candidate promoted| D[CD job]
    C -->|Failure| Y[Stop: CD blocked]
    C -->|No candidate| N[CD skipped]
    D --> E[Validate provenance and checksum]
    E -->|Pass| F[Register model]
    E -->|Fail| Z[Reject candidate]
```

## Why orchestration is more than sequencing

A production-minded pipeline must encode dependency semantics. A downstream job should not run merely because a previous job finished; it should run only when its required conditions are satisfied.

The workflow implements:
- CI failure blocks CT and CD.
- CT failure blocks CD.
- no promoted candidate causes CD to be skipped.
- CD consumes the candidate generated in the same orchestration run.
- provenance and checksum are checked before registry update.

Standalone phase workflows remain available for isolated testing.

## Hosted validation

Run `42176888963`, commit `a0b45fd5a18e4737e3fa9aad0a59dcb199469bfa`:
- CI accuracy 0.7776; ROC-AUC 0.8617.
- CT covariate shift: 10/20 features drifted.
- Baseline accuracy 0.7307.
- Candidate accuracy 0.7653.
- Improvement 3.47 percentage points.
- Candidate F1 0.7702; ROC-AUC 0.8500.
- Registry version `v20261106T065115Z-ab43dbfe`.
- Candidate and registry model SHA-256 both equal `6c2b0e0b7bbbd7b28fa30662364c018f54da65b98e984445530aada10166d4db`.

## Why same-run handoff is valuable

It reduces ambiguity about which CI result, CT decision and model candidate are connected. It also makes provenance easier to audit.
