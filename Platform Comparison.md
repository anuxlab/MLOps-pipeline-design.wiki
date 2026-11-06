# Platform Comparison

This project is inspired by Google's MLOps lifecycle guidance. The following comparison explains how its simulated components relate to commonly used MLOps platforms. It is a capability comparison, not a claim that this repository integrates with these products.

## 1. Conceptual mapping

| Capability | This project | MLflow | Azure Machine Learning | Vertex AI | Kubeflow Pipelines | TFX |
|---|---|---|---|---|---|---|
| Orchestration | GitHub Actions | Usually integrates with an orchestrator | Managed pipeline jobs | Managed pipelines | Kubernetes-native DAGs | Component pipelines |
| Experiment tracking | JSON/CSV reports | Tracking server | Job/experiment tracking | Experiments | Depends on integrations | Metadata/ML Metadata |
| Model registry | Filesystem simulation | Model Registry | Model assets/registry | Model Registry | Integrations/custom | Model registry integration |
| Data validation | Python contracts | User-defined/integrated | Components and data assets | Components/validation tooling | Components | ExampleGen/Statistics/Schema |
| Model monitoring | Simulated evaluation | Integrations/custom | Monitoring services | Model Monitoring | Custom components | Monitoring integrations |
| Deployment | No live deployment | Not a serving platform alone | Managed endpoints | Endpoints | Requires serving layer | Requires serving layer |

## 2. MLflow

MLflow provides experiment tracking for parameters, metrics, tags and artifacts, plus model packaging and a Model Registry for versioned model lifecycle management. It can complement a separate orchestrator and serving platform.

In this project, MLflow could replace or augment the local report/registry layer while GitHub Actions remains the workflow trigger and CI orchestrator.

Documentation: https://mlflow.org/docs/latest/  
Model Registry: https://mlflow.org/docs/latest/ml/model-registry/

## 3. Azure Machine Learning

Azure ML provides managed compute, data/model assets, pipeline jobs, environments and online/batch deployment capabilities. A mapping would be:
- GitHub Actions or Azure DevOps for source CI;
- Azure ML pipeline components for CT;
- registered model/environment assets for registry;
- managed online endpoints for serving;
- Azure monitoring services and custom evaluation jobs for telemetry.

Documentation: https://learn.microsoft.com/azure/machine-learning/

## 4. Google Cloud Vertex AI

The whitepaper's conceptual context is Google Cloud. Vertex AI offers managed training, pipeline orchestration, model registry, endpoints and monitoring-related capabilities. This repository does not use Vertex AI; GitHub Actions and a filesystem registry are used to keep the experiment portable and credential-light.

Documentation: https://cloud.google.com/vertex-ai/docs

## 5. Kubeflow Pipelines

Kubeflow Pipelines is appropriate where a team operates Kubernetes and wants containerized, portable pipeline components, DAG execution, artifact passing and caching. It generally requires a Kubernetes platform and associated operations.

Documentation: https://www.kubeflow.org/docs/components/pipelines/

## 6. TensorFlow Extended (TFX)

TFX offers a TensorFlow-oriented production pipeline with components for ingestion, statistics, schema validation, transformation, training, evaluation, infrastructure validation and model pushing. It is especially relevant to TensorFlow-centric workflows.

Documentation: https://www.tensorflow.org/tfx

## 7. Which platform is best?

There is no universal best choice. Consider existing cloud footprint, security requirements, data gravity, framework ecosystem, operational skills, serving needs, governance, cost and portability.

Do not claim a named company uses a specific internal architecture unless a reliable public engineering publication or case study supports that exact claim. Vendor documentation proves product capability, not company adoption.
