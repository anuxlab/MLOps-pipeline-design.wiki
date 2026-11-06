# Phase 7 — Benchmarking and Experiments

## Objective

Run a repeatable matrix of positive and negative scenarios, compare observed outcomes with expectations and publish machine-readable evidence.

## Experiment matrix

The benchmark includes:
- CI validation;
- CT stable, covariate-shift and concept-drift scenarios;
- monitoring normal, prediction-drift and quality-degradation scenarios;
- optional negative tests for corrupted CT data and invalid monitoring input.

## Hosted validation

Run `42180186664`, commit `7cd95710e9071d24ed1b46b9e6004b78e9ed9c2b`:
- Python 3.11.18, Ubuntu hosted runner.
- 37 tests passed.
- Automatically discovered Phase 5 registry artifact.
- 9 experiments executed.
- 9/9 expectations met.
- Benchmark artifact `phase7-benchmark-42180186664-1`, artifact ID `13485315544`.
- ZIP integrity verified.

## Per-experiment observations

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

The child-command wall times sum to approximately 7.912 seconds. This excludes workflow setup, dependency installation, tests, artifact discovery/download and upload.

## Resource measurement limitation

The benchmark uses `resource.getrusage(RUSAGE_CHILDREN).ru_maxrss`. This is a cumulative child-process high-water mark. Subtracting it between child commands is not a reliable per-experiment peak-memory measurement. In the observed run, one row reported 178,328 while others reported zero. Zero does not mean zero memory use.

A better implementation should isolate each experiment in its own process/container and capture its peak RSS independently.

## Benchmark interpretation

The run demonstrates that the scenario expectations were met. It does not establish production throughput, latency, capacity or statistical repeatability: each scenario ran once on a shared hosted runner.
