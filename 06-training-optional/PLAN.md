# 06-training-optional (Plane F, optional)

## Purpose

Fine-tuning infrastructure (LoRA and QLoRA), held outside the main request path. It is built only for a use case whose evals show prompting and RAG have reached a quality ceiling.

## Status

**Off by default.** Planned as `docs/adr/0002-optional-training-plane.md` (not yet written). None of the four job descriptions asks for training. Build this plane only when a named use case needs it.

## Components

- `dataset-versioning/`: golden and training sets, with lineage and licenses
- `lora-qlora-jobs/`: Kubernetes Jobs for adaptation runs
- `gpu-scheduling/`: time-slicing or MIG, quota per team, priority classes
- `experiment-tracking/`: MLflow runs, metrics, and artifacts
- `promotion-registry/`: eval gate required, owner sign-off
- `serving-handoff/`: KServe or vLLM, canary through the release gates

## Entry condition

A use case's eval results show a gap that prompt changes and RAG have not closed, and the owner approves the cost.

## Done when

One use case is trained, evaluated against the same gate as any other change, and promoted or rejected with its evidence on file.
