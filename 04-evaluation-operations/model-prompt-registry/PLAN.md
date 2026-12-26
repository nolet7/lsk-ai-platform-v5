# model-prompt-registry

- **Plane:** D. Evaluation and operations
- **Architecture box:** Model + prompt reg. (versions, owners, approved models)
- **JD sources:** JD 3 (model and prompt lifecycle ownership)

## Purpose

The record of which model versions and prompt versions exist, who owns each, which are approved for which risk tier, and which are live where.

## Create here

- Model entries: provider, model id, version, approved tiers, and approval date.
- Prompt entries: links to `01-experience/prompt-studio` versions.
- Approval workflow: a model is added to the approved list only after eval results and a risk review.
- Deprecation: a retired model or prompt blocks new deployments.

## Done when

Every live model and prompt version can be looked up here with its owner, approvals, and eval results.
