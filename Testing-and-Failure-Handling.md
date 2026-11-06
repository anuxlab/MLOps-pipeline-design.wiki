# Testing and Failure Handling

## Testing layers

- Unit/component tests for Python logic.
- Data-contract tests for schema and invalid values.
- Model-quality gates for baseline and candidate performance.
- Workflow-level tests for artifact handoff and orchestration.
- Scenario tests for drift, degradation and invalid input.
- Integrity checks for model artifacts and registry metadata.

## Negative scenarios

| Scenario | Expected behaviour |
|---|---|
| Invalid schema | Reject before training |
| Missing/non-finite features | Reject invalid data |
| Invalid target values | Reject contract violation |
| Forced CI gate failure | Fail CI and block downstream stages |
| Corrupted CT input | Reject before training |
| Candidate fails quality/improvement gate | Do not promote |
| Provenance mismatch | Reject delivery |
| SHA-256 mismatch | Reject delivery |
| Invalid monitoring input | Reject before inference |
| Prediction drift | Emit alert |
| Quality degradation | Emit alert |

## Failure propagation

In integrated orchestration, CI failure blocks CT and CD; CT failure blocks CD; no promotable candidate causes CD to be skipped; and CD validates provenance/checksum before registry update.

## Interpreting non-zero exit codes

Some benchmark scenarios deliberately expect a non-zero exit code. Corrupted data and invalid monitoring input should be rejected. The benchmark passes when the observed result matches the expected outcome; a non-zero code is not automatically a benchmark failure.
