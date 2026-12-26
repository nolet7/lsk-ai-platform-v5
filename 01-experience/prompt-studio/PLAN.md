# prompt-studio

- **Plane:** A. Experience
- **Architecture box:** Prompt studio (versioned prompts, review, rollback)
- **JD sources:** JD 3 (own the model and prompt lifecycle)

## Purpose

Authoring and version control for prompts, with review before a prompt reaches production, and one-step rollback.

## Create here

- Prompt store: each prompt has an id, immutable versions, a diff view, and an owner.
- Review step: a second person approves a version before it can be promoted.
- Promotion: a version is referenced by its id in `04-evaluation-operations/model-prompt-registry`.
- Rollback: point the use case back to the previous version id.

## Steps

1. Make versions immutable from the first release.
2. Require the eval harness to run on a prompt change before review.
3. Log every promotion and rollback as an audit event (`05-governance-compliance/audit-evidence`).

## Done when

Any prompt change in production can be traced to a reviewer, an eval run, and a rollback path.
