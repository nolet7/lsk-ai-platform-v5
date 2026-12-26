# gpu-scheduling

- **Plane:** F. Training (optional)
- **Architecture box:** GPU scheduling (time-slice or MIG, priority classes)

## Purpose

Share GPU capacity between teams fairly, with quotas and priorities, so training never starves serving.

## Create here

- Quota per team, and priority classes where serving outranks training.
- GPU sharing mode: time-slicing for small jobs, MIG for isolated slices.

## Done when

A training job that exceeds its team quota waits, and a serving pod preempts training when capacity is short.
