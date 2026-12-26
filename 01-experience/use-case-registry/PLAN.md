# use-case-registry

- **Plane:** A. Experience
- **Architecture box:** Use-case registry (owner, tier, status, lifecycle tracking)
- **JD sources:** JD 2 (self-service onboarding), JD 3 (model and prompt lifecycle)

## Purpose

The single list of every AI use case: who owns it, how risky it is, what stage it is in, and which models, prompts, and keys it uses.

## Create here

- Data model: use-case id, owner, business unit, risk tier (from `05-governance-compliance/risk-tiering`), lifecycle stage (Idea, Register, Build, Evaluate, Deploy, Monitor, Retire), linked prompt and model versions, linked virtual keys.
- API to create, read, and move a use case between stages.
- Rule: a use case cannot move to Deploy without an approved DPIA and a passing release gate.

## Steps

1. Define the schema and the stage transitions first.
2. Wire the stage-transition rule to `04-evaluation-operations/release-gates` and `05-governance-compliance/dpia-model-cards`.
3. Feed the dashboards from this registry so cost and quality roll up by use case.

## Done when

Every running endpoint in the gateway maps to exactly one registered use case.
