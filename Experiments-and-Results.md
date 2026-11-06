# Experiments and Results

The values below were observed in GitHub-hosted workflow runs.

## Validation ledger

| Phase | Run ID | Result |
|---|---:|---|
| Phase 1 | `42162795127` | Baseline metrics collected |
| Phase 2 | `42163777779` | 11/11 tests passed |
| Phase 3 | `42175857188` | Covariate-shift candidate promoted |
| Phase 4 | `42175951737` | Registry version and checksum verified |
| Phase 5 | `42176888963` | Integrated CI → CT → CD completed |
| Phase 6 | `42178707720` | Normal monitoring healthy |
| Phase 7 | `42180186664` | 9/9 expectations met |

## Phase 7 scenario matrix

| Experiment | Return code | Wall time (s) | Expected outcome |
|---|---:|---:|---|
| CI | 0 | 0.870832 | Pass |
| CT stable | 0 | 0.900642 | Pass; no retraining |
| CT covariate shift | 0 | 0.884845 | Pass; candidate path |
| CT concept drift | 0 | 0.917560 | Pass; performance-triggered retraining |
| CT corrupted data | 1 | 0.860357 | Expected rejection |
| Monitoring normal | 0 | 0.855682 | Healthy |
| Monitoring prediction drift | 0 | 0.890262 | Alert |
| Monitoring quality degradation | 0 | 0.878889 | Alert |
| Monitoring invalid input | 1 | 0.853394 | Expected rejection |

Overall 9/9 expectations were met. Child-command wall times sum to approximately 7.912 seconds; this excludes workflow setup, dependencies, tests, artifact discovery/download and upload.

## CT scenario observations

| Scenario | Feature drift | Behaviour |
|---|---|---|
| Stable | 0/20 | No retraining |
| Covariate shift | 10/20 | Candidate promoted |
| Concept drift | 0/20 | Baseline-performance trigger caused retraining |
| Corrupted data | — | Rejected before training |

Covariate-shift run: baseline accuracy 0.7307; candidate accuracy 0.7653; improvement approximately 0.0347; candidate ROC-AUC 0.8500.

Concept-drift candidate: accuracy 0.7827; ROC-AUC 0.8580. This result is specific to the constructed synthetic scenario and should not be generalized.

## Monitoring observations

| Scenario | PSI | Accuracy | ROC-AUC | Outcome |
|---|---:|---:|---:|---|
| Normal | 0.007537 | 0.773 | 0.870251 | No alert |
| Prediction drift | 0.218046 | 0.755 | 0.870251 | PSI alert |
| Quality degradation | 0.007537 | 0.227 | 0.129749 | Accuracy alert |
| Invalid input | — | — | — | Rejected before inference |

Prediction drift crossed PSI threshold 0.20. Quality degradation crossed accuracy alert threshold 0.65.

## Resource-measurement caveat

The benchmark's child RSS delta uses `resource.getrusage(RUSAGE_CHILDREN).ru_maxrss`. This is a cumulative high-water mark; subtraction does not reliably measure per-command peak memory. The observed run reported 178,328 for one row and zero for others. Those zero values must not be interpreted as zero memory consumption. A better design isolates each experiment and measures its peak RSS independently.

## Inspecting evidence

Open the repository's Actions tab, locate the run ID, inspect its summary/logs, download its artifacts and verify report metadata, checksums and source-run references. Run IDs may require repository access.
