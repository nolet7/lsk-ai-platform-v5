# 05-governance-compliance (Plane E)

## Purpose

The rules and evidence that sit under every other plane: how risky a use case is, what review it needed before launch, what was logged, where secrets live, how long data is kept, and where sensitive data may be stored.

## Components

- `risk-tiering/`: ISO 42001 and NIST alignment, EU AI Act class
- `dpia-model-cards/`: a DPIA and model card per use case, approved before launch
- `audit-evidence/`: immutable store for tool calls and decisions
- `secrets-kms/`: Vault or cloud KMS, rotated keys
- `retention-hold/`: legal hold, deletion, and tenant exit rules
- `sensitive-data/`: HIPAA-ready PHI handling, residency, and access policy

## Principle

Governance is a set of rules the platform enforces, not a document beside it. Where a rule can be checked in code, it is checked in code.

## Done when

Every use case has a tier, an approved DPIA and model card, and an audit trail, and each rule here is enforced by a named component.
