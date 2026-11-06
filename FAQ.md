# Frequently Asked Questions

## Is this a production MLOps platform?
No. It is a research-oriented implementation demonstrating lifecycle concepts in GitHub Actions. Registry and delivery are filesystem simulations.

## Does it deploy a model to a cloud endpoint?
No. CD validates and registers a versioned artifact; it does not deploy a live endpoint.

## Why are workflows manually triggered?
Manual execution makes experiments controlled and avoids unnecessary runs on every push.

## Why use synthetic data?
It enables repeatable tests of covariate shift, concept drift, quality degradation and invalid input. Real-world validity still requires representative data.

## Covariate shift versus concept drift?
The covariate-shift scenario changes feature distributions and is detected with feature-level statistical tests. The concept-drift scenario can degrade the input/target relationship without corresponding feature-distribution change; here, baseline performance degradation can trigger retraining even when no feature KS test is flagged.

## Does a PSI alert prove the model is inaccurate?
No. PSI indicates distribution change, not necessarily performance loss. It is a signal for investigation.

## Why can an experiment return non-zero and still pass?
Some experiments are negative tests. Corrupted data and invalid monitoring input are expected to be rejected. Phase 7 checks whether observed behaviour matches expectation.

## What does SHA-256 prove?
It checks that artifact bytes match a recorded digest. It does not establish model quality, fairness, security or suitability.

## Where are the metrics and run IDs?
See [[Experiments and Results]] and inspect the corresponding GitHub Actions run and artifacts.
