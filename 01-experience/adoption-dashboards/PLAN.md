# adoption-dashboards

- **Plane:** A. Experience
- **Architecture box:** Adoption dashboards (usage, cost, quality per business unit)
- **JD sources:** JD 1 (cost attribution across business units; dashboards for adoption, cost, and quality)

## Purpose

Show leaders and teams who uses AI, what it costs, and whether quality holds, broken down by business unit and use case.

## Create here

- Usage view: requests, active users, and tokens, by business unit and use case.
- Cost view: spend by virtual key, team, and model, with budget burn.
- Quality view: eval scores and guardrail pass rates over time, from `04-evaluation-operations/eval-harness`.

## Steps

1. Source cost data from the virtual-key tags the gateway emits, so attribution is exact.
2. Source quality data from the eval harness, not from ad hoc spot checks.
3. Build the views from the use-case registry, so every number maps to an owner.

## Done when

A business-unit lead can see their cost and quality for last month without asking an engineer.
