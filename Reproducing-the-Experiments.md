# Reproducing the Experiments

## Prerequisites

- Access to the GitHub repository and permission to run Actions workflows.
- Python environment compatible with the repository dependency configuration for local runs.
- No external cloud account or cloud deployment credentials for the demonstrated simulated workflow.

## Run a workflow

1. Open the repository on GitHub.
2. Select **Actions**.
3. Choose the workflow for the desired phase.
4. Select **Run workflow**.
5. Choose the scenario and other available inputs.
6. Start the run and inspect the job logs.
7. Download and retain uploaded artifacts.

The exact workflow filenames and input options in `.github/workflows/` are authoritative; consult the current source rather than relying on stale copied commands.

## Suggested order

1. Phase 1: establish baseline.
2. Phase 2: validate CI and negative cases.
3. Phase 3: test stable and drift scenarios.
4. Phase 4: register an eligible candidate.
5. Phase 5: exercise integrated orchestration.
6. Phase 6: monitor a registered model.
7. Phase 7: run the benchmark matrix.

Phase 4, 6 and 7 depend on discoverable candidate/registry artifacts. Phase 5 is the preferred demonstration of complete CI → CT → CD handoff.

## Artifact handling

Do not rename or manually edit model artifacts when testing provenance validation. Preserve the uploaded artifact and metadata so checksum and source-run checks remain meaningful.

## Workflow trigger policy

The project workflows are designed for manual execution using `workflow_dispatch`, not automatic execution on every push.
