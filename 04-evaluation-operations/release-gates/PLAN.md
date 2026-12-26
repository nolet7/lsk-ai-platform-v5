# release-gates

- **Plane:** D. Evaluation and operations
- **Architecture box:** Release gates (canary, auto-rollback, multi-env promotion)
- **JD sources:** JD 1 (release gates and rollback), JD 3 (evaluations gating releases)

## Purpose

Control how a change moves from dev to staging to production: canary first, automatic rollback when signals go bad, and a promotion rule for each environment.

## Create here

- Promotion rules per environment: which eval results and approvals are required.
- Canary controller: shifts a small share of traffic, compares it to baseline, then promotes or stops.
- Auto-rollback: returns to the last good version when error rate, latency, or guardrail signals breach thresholds.
- Gate log: every decision with its evidence.

## Steps

1. Build the promotion rules as config, and enforce them in CI.
2. Add canary with manual promotion first.
3. Automate promotion and rollback only after the thresholds are proven in staging.

## Depends on

`eval-harness`, `opentelemetry`, `slo-budgets`, `iac-cicd`.

## Done when

A canary with a seeded regression rolls back without a human, and the gate log shows why.
