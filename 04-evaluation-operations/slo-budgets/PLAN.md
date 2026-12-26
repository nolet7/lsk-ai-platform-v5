# slo-budgets

- **Plane:** D. Evaluation and operations
- **Architecture box:** SLOs + budgets (burn-rate alerts, on-call runbooks)
- **JD sources:** JD 1 (SLOs and dashboards)

## Purpose

Define what "good enough" means as numbers, alert when the error budget burns too fast, and link every alert to a runbook.

## Create here

- SLO definitions per service: availability, latency at p95, and guardrail pass rate.
- Error budgets and burn-rate alert rules (fast and slow windows).
- Alert-to-runbook mapping, pointing to `docs/runbooks/`.

## Done when

Each SLO has an alert, each alert has a runbook, and a deliberate latency injection triggers the burn alert.
