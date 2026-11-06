# Experiments, Results and Evidence

## 1. Evidence ledger

| Phase | GitHub run | Artifact / identity | Evidence |
|---|---:|---|---|
| 1 | `42162795127` | `13477691253` | Baseline metrics and resource profile |
| 2 | `42163777779` | Four report/candidate files | 11 tests; data and quality gates |
| 3 | `42175857188` | `13482578103` | Covariate shift; 10/20 drifted; candidate promoted |
| 4 | `42175951737` | `13482543311` | Registry version and checksum validation |
| 5 | `42176888963` | `13482679410` | Integrated CI–CT–CD and same-run handoff |
| 6 | `42178707720` | `13484152722` | Normal monitoring validation |
| 7 | `42180186664` | `13485315544` | 37 tests; 9/9 expectations |

## 2. Phase 5 provenance used by Phase 7

The benchmark discovery step selected Phase 5 run `42176888963`, artifact `phase5-registry-42176888963-1`, artifact ID `13482679410`. The registry version was `v20261106T065115Z-ab43dbfe`. Its model SHA-256 was `6c2b0e0b7bbbd7b28fa30662364c018f54da65b98e984445530aada10166d4db`. The same model version and digest appear in Phase 7 monitoring reports, supporting that the intended registry asset was evaluated.

## 3. Phase 7 artifact

Artifact name: `phase7-benchmark-42180186664-1`. Artifact ID: `13485315544`. Uploaded size: 25,103 bytes. The archive contained 26 files, including JSON/CSV summaries and per-scenario reports. The supplied ZIP passed its CRC/integrity test.

## 4. Evidence interpretation

- A workflow run ID identifies the execution; it does not by itself prove every claim.
- An artifact ID identifies an uploaded artifact; inspect its contents for the relevant report.
- A matching checksum verifies byte identity relative to the recorded digest.
- A passing negative test means invalid input was rejected as expected.
- Missing measurements should remain missing; do not infer or fabricate them.

## 5. Reproduction checklist

1. Open repository **Actions**.
2. Locate the relevant run ID.
3. Inspect workflow summary and logs.
4. Download the artifact.
5. Verify report metadata and source-run references.
6. Recompute SHA-256 where applicable.
7. Record the commit, runner, Python version, inputs and artifact IDs when publishing new results.
