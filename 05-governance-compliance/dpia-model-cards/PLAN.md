# dpia-model-cards

- **Plane:** E. Governance and compliance
- **Architecture box:** DPIA + model cards (per use case, approved before launch)
- **JD sources:** JD 4 (regulated setting)

## Purpose

Document what each use case does, what data it touches, what could go wrong, and who approved it, before it goes live.

## Create here

- DPIA template: purpose, data categories, risks, mitigations, residual risk, approver.
- Model card template: model and version, intended use, limits, eval results, known failure modes.
- Approval record per use case, linked from the use-case registry.

## Rule

The release gate refuses a Deploy stage for any use case without an approved DPIA and model card.

## Done when

A use case cannot reach production without both documents approved, and the links resolve from the registry.
