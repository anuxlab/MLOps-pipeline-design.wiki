# Limitations and Roadmap

## Current limitations

- **Synthetic data:** results demonstrate pipeline behaviour, not performance on a real business dataset.
- **Filesystem registry:** lacks durability, concurrency control, access policies and managed lineage features.
- **Simulated delivery:** no live API, container, batch service or cloud endpoint is deployed.
- **Monitoring simulation:** generated evaluation data is used; no production telemetry stream is connected.
- **Resource profiling:** Phase 7's cumulative child RSS delta is not a reliable per-experiment peak-memory metric.
- **Security/governance:** this is not a complete enterprise compliance, IAM, secrets or audit solution.

## Recommended roadmap

### Near term
- Replace cumulative RSS deltas with isolated per-experiment measurements.
- Add multi-seed experiments and confidence intervals.
- Add a representative public dataset with documented licensing.
- Pin dependencies and capture environment metadata.
- Link dataset version, code commit, configuration and model artifact in lineage.

### Intermediate
- Replace filesystem registry with MLflow Model Registry or a managed equivalent.
- Store artifacts in durable object storage.
- Add containerized inference and staging smoke tests.
- Add rollback and release-approval gates.
- Monitor a persistent evaluation/telemetry store.

### Production-oriented
- Add role-based access control and protected environments.
- Add model cards, data sheets and documented acceptance criteria.
- Add alert routing, incident runbooks and service-level objectives.
- Add application-appropriate privacy, fairness, robustness and security evaluation.
- Validate the complete lifecycle on a real workload before making production-readiness claims.

## Interpretation

The strongest contribution is the executable demonstration of lifecycle control, gates, artifact handoff and scenario-based validation in a constrained CI environment. Its value is educational and architectural; it should not be presented as a production MLOps platform.
