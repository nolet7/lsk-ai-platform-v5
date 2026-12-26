# risk-tiering

- **Plane:** E. Governance and compliance
- **Architecture box:** Risk tiering (ISO 42001, NIST, EU AI Act class)
- **JD sources:** No direct row in the JD table. JD 4 (regulated setting) is the main driver.

## Purpose

Assign each use case a risk tier, which then decides its controls: guardrail strictness, HITL requirements, review depth, and allowed models.

## Create here

- Tier definitions (for example low, medium, high) with the criteria for each.
- Questionnaire that the use-case owner completes, mapped to ISO 42001 and NIST AI RMF categories, with an EU AI Act class field.
- Tier-to-controls mapping, read by the gateway, agent runtime, and registry.

## Done when

Every registered use case has a tier, and the tier changes which controls the platform applies.
