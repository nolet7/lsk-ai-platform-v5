# lora-qlora-jobs

- **Plane:** F. Training (optional)
- **Architecture box:** LoRA / QLoRA jobs (Kubernetes Jobs, GPU quota per team)

## Purpose

Run adaptation jobs as Kubernetes Jobs. Use LoRA when GPU memory allows, and QLoRA when it does not.

## Create here

- Job templates for LoRA and QLoRA, with pinned base model versions.
- Config for hyperparameters, stored with each run.
- Checkpoint and artifact output to the experiment tracker.

## Done when

A training job runs from a template, is reproducible from its recorded config, and writes its artifacts to tracking.
