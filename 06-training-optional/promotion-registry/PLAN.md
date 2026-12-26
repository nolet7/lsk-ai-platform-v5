# promotion-registry

- **Plane:** F. Training (optional)
- **Architecture box:** Promotion to registry (eval gate required, owner sign-off)

## Purpose

The only route by which a trained model becomes eligible for serving. It enforces the same eval gate and sign-off as every other model.

## Create here

- Promotion request with run id, dataset version, eval results, and owner sign-off.
- Link into `04-evaluation-operations/model-prompt-registry`.

## Done when

A model cannot be served unless it has passed the eval gate and has a recorded owner sign-off.
