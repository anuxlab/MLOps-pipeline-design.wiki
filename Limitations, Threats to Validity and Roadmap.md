# Limitations, Threats to Validity and Roadmap

## 1. What has been demonstrated

Across the seven phases, the project demonstrates:
- reproducible baseline training and metric/resource artifacts;
- CI data contracts, transformation isolation, automated tests and quality gates;
- CT decisions based on statistical feature drift and baseline performance;
- candidate promotion based on explicit quality policy;
- provenance-aware registration and SHA-256 integrity validation;
- conditional CI–CT–CD orchestration;
- monitoring that distinguishes distribution drift, quality degradation and invalid input;
- artifact discovery and benchmark evidence publication.

## 2. Threats to validity

| Threat | Implication |
|---|---|
| External validity | Synthetic data and a small binary classifier do not represent real industry workloads |
| Statistical validity | Phase 7 scenarios ran once; no confidence intervals or repeatability estimates |
| Measurement validity | Child RSS delta is not a valid per-experiment peak-memory measurement |
| Concept-drift construction | Trigger is baseline performance degradation, not a general feature-only concept-drift detector |
| Operational validity | Ephemeral CI runners are not persistent production training/serving infrastructure |
| Security validity | No adversarial, identity, privacy or supply-chain assurance is claimed |

## 3. Key limitations

### Synthetic data
Metrics demonstrate pipeline behaviour, not expected performance on a real finance, healthcare, industrial or recommendation dataset.

### Filesystem registry
No durable managed storage, concurrent transaction guarantees, role-based access control or managed lineage.

### Simulated deployment
No live API, batch service, container deployment or cloud endpoint.

### Monitoring
No real traffic telemetry, delayed-label ingestion, alert routing or incident response.

### Benchmark measurement
The `resource.getrusage(RUSAGE_CHILDREN).ru_maxrss` value is a cumulative high-water mark. Per-child subtraction is unreliable; zero deltas do not mean zero memory usage.

## 4. Recommended next phases

1. Replace filesystem registry with MLflow or a managed registry while preserving manifest/checksum contracts.
2. Add dataset versioning and lineage, e.g. DVC/lakeFS or cloud-native data assets.
3. Containerize pipeline components and pin images/dependencies.
4. Add model signature and inference contract tests.
5. Add FastAPI serving, integration tests, load tests and container scanning.
6. Deploy to a non-production managed endpoint; implement canary/shadow and rollback.
7. Capture inference telemetry and delayed labels; schedule/event-trigger CT.
8. Add fairness, calibration, explainability, privacy and security gates as appropriate.
9. Fix per-process resource profiling and run 3–5 benchmark repeats per scenario.
10. Add scheduled/event-driven policies only after governance, concurrency and cost controls exist.

## 5. Conclusion

The key result is not that a synthetic model is production-ready. It is that lifecycle gates, retraining decisions, artifact handoff, lineage, integrity checks and negative tests can be made explicit and auditable in a constrained CI environment. Production adoption requires managed infrastructure, representative data, serving, telemetry, security, rollout and operational ownership.
