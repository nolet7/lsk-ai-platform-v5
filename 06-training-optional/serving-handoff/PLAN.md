# serving-handoff

- **Plane:** F. Training (optional)
- **Architecture box:** Serving handoff (KServe or vLLM; canary via release gates)

## Purpose

Hand a promoted model to the serving stack, and roll it out through the same canary and rollback path as every other change.

## Create here

- Serving manifests for KServe or vLLM, managed through GitOps.
- Routing entry in `02-gateway-agents/routing-fallback` for the new model alias.
- Canary configuration handed to `04-evaluation-operations/release-gates`.

## Done when

A promoted model serves behind the gateway, and a bad canary rolls back without manual steps.
