# Technical FAQ

## What is the difference between CI, CT and CD?
CI validates code, data contracts, transformations and baseline quality. CT decides when to retrain and evaluates the candidate. CD packages, registers and releases an accepted model version.

## Why is ML CI different from ordinary software CI?
ML CI must test data schemas, feature contracts, preprocessing, labels and model metrics, not just source code.

## Does continuous training mean retraining after every commit?
No. CT should follow a policy such as new labelled data, schedule, drift or performance degradation.

## What is covariate shift?
A change in \(P(X)\) between training and serving while \(P(Y\mid X)\) is assumed stable. The covariate-shift scenario flagged 10 of 20 features.

## Why did concept drift trigger retraining when KS detected no drift?
The scenario changed the target relationship while feature marginals remained similar. KS flagged 0/20 features, but baseline performance fell below its trigger threshold.

## Can concept drift be detected without labels?
Not reliably in the general case. Unlabelled features can indicate covariate or prediction drift, but verifying a change in \(P(Y\mid X)\) usually requires labels or a trustworthy proxy.

## What does the KS p-value mean?
It quantifies how surprising the observed sample difference is under the null that the samples come from the same continuous distribution. It is not business impact or causality.

## Why use an aggregate drift fraction?
A per-feature alert can be noisy. Requiring at least 30% of features to be significant reduces isolated alerts, but production thresholds must account for multiple testing and feature importance.

## What is PSI?
A binned measure of distribution difference between reference and current populations. PSI 0.218046 exceeded the configured 0.20 threshold and generated an alert.

## Why did quality degradation alert with low PSI?
Accuracy was 0.227 and ROC-AUC 0.129749 while PSI stayed at 0.007537. Stable input/prediction distributions do not guarantee predictive validity.

## Why compute accuracy in monitoring?
When labels are available, accuracy and ROC-AUC provide direct quality evidence. Online labels may be delayed, so real systems need label-maturity windows.

## What is a model registry?
A governed store of model versions, artifacts, metadata, lineage and lifecycle state.

## Why SHA-256?
To detect byte-level changes relative to the recorded digest. A matching digest proves file identity, not model correctness or data provenance by itself.

## What is artifact lineage?
The traceable relationship between model artifact and source commit, pipeline run, input data/configuration, evaluation report and registry version.

## Why did Phase 5 use same-run artifacts?
To avoid selecting a candidate from an unrelated run and connect CI, CT and CD outputs to one workflow execution.

## Why do Phase 6/7 need artifact discovery?
They are separate workflow runs and must identify and record exactly which successful registry artifact they consume.

## Why can expected failures count as successful benchmark outcomes?
A negative test passes when invalid input is rejected as intended. Requiring every command to return zero would misclassify correct rejection as failure.

## Does this project deploy a live endpoint?
No. CD updates a filesystem registry and environment pointer.

## How would this map to Azure ML?
CI can remain in GitHub Actions/Azure DevOps; CT becomes Azure ML pipeline components; models/environments are registered as workspace assets; CD deploys to managed endpoints; monitoring uses Azure services and custom jobs.

## What is MLflow's role?
MLflow tracks parameters, metrics, code versions and artifacts; its Model Registry manages versioned models and lineage. It need not be the orchestrator or serving platform.

## When is Kubeflow useful?
When a team operates Kubernetes and needs containerized, portable DAG workflows, component reuse, artifact passing and scalable orchestration.

## When is TFX useful?
For TensorFlow-centric pipelines using standard ingestion, statistics, schema validation, transform, training, evaluation and model-pushing components.

## Which platform is best?
There is no universal answer. Choose based on cloud footprint, security, data gravity, platform skills, serving requirements and cost.

## Can we claim a particular company uses a platform?
Only with a reliable public engineering case study supporting that exact claim. Vendor documentation proves product capability, not company adoption.

## What is the key Phase 7 result?
Nine experiments ran, all nine expected outcomes were met, 37 tests passed and the benchmark artifact was uploaded.

## Are runtime values production performance?
No. These are single-run timings on a shared hosted runner, useful as a functional baseline rather than production throughput or latency claims.

## Why are most memory deltas zero?
The measurement uses a cumulative child-process high-water counter. Later processes may not exceed the earlier peak. Per-process measurement is required.

## What is the most important next step?
Preserve the contracts and reports while replacing simulated registry, deployment and monitoring with managed services, then validate on representative data and real serving traffic.
