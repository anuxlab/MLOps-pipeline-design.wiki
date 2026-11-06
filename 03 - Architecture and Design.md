# 03 — Architecture and Design

## 3.1 Architectural overview

```mermaid
flowchart TD
    A[Git repository: source, configs, tests] --> B[GitHub Actions workflow]
    B --> C[Data contract validation]
    C --> D[Training and evaluation]
    D --> E[Metrics and candidate artifacts]
    E --> F[CT decision and promotion gate]
    F --> G[CD provenance and checksum validation]
    G --> H[Filesystem model registry]
    H --> I[Monitoring]
    H --> J[Benchmarking]
    I --> K[Reports and alert records]
    J --> L[JSON/CSV benchmark evidence]
```

## 3.2 Code and configuration separation

The implementation separates Python logic, configuration and workflow orchestration:
- `src/mlops_lab/` contains reusable pipeline logic.
- `configs/` holds phase-specific configuration.
- command-line entry points expose repeatable phase execution.
- `scripts/` contains discovery and benchmark utilities.
- `.github/workflows/` defines manual workflows and dependencies.
- tests validate contracts and expected failure behaviour.

Consult the current repository tree for exact filenames because the source repository is authoritative.

## 3.3 Workflow execution environment

The hosted runner provides an ephemeral Ubuntu environment. Dependencies are installed or restored through caching; workflow artifacts are uploaded to bridge jobs or separate workflow runs. A runner's local filesystem must not be treated as durable shared storage.

## 3.4 Artifact contracts

A useful model artifact is more than a serialized estimator. It should be associated with:
- model file and format;
- model version;
- source commit and workflow run;
- training/evaluation configuration;
- feature schema or model signature;
- metrics and acceptance decision;
- creation metadata;
- checksum.

The project emphasizes candidate discovery and provenance checks so that delivery does not silently consume an unrelated or modified artifact.

## 3.5 Registry simulation

The filesystem registry stores versioned model artifacts and environment pointers such as `dev`, `staging` and `prod`. The environment pointer identifies which registered version is selected for that environment.

This simulates registry lifecycle mechanics. It does not provide concurrent transactions, access controls, durable storage, approval workflows or managed lineage features of a production registry.

## 3.6 Integrity versus trust

SHA-256 verifies byte identity relative to a trusted digest. It can detect accidental or unauthorized changes if the expected digest is protected. A checksum alone does not prove:
- that the model was trained on approved data;
- that the model meets quality or fairness requirements;
- that the source run is trustworthy;
- that dependencies or training code are secure.

Integrity must be combined with provenance, access control and validation.
