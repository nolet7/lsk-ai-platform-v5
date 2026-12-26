# experiment-tracking

- **Plane:** F. Training (optional)
- **Architecture box:** Experiment tracking (MLflow runs, metrics, artifacts)

## Purpose

Record every training run's parameters, metrics, and artifacts, so runs can be compared and reproduced.

## Create here

- MLflow server config, with access control matched to the use case.
- Logging conventions: dataset version, base model, config hash, and eval metrics on every run.

## Done when

Two runs can be compared side by side, and each run links to its dataset version.
