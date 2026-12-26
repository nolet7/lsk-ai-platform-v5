# runbooks

- **Plane:** Reference (feeds Evaluation and operations)

## Purpose

Tell the on-call engineer what to do when an alert fires, without needing the author.

## Create here

One runbook per alert or failure mode, named after the alert. Each has: symptom, dashboard link, first checks, mitigation (including rollback to the last good release), escalation, and what to record afterward.

## Starting list

- Gateway latency or error-rate burn (SLO breach)
- Provider outage and fallback triggered (routing circuit open)
- Spend cap reached for a team or app
- Guardrail failure rate spike (fail-closed blocking legitimate traffic)
- MCP server unavailable or permission-check failures
- Sandbox time-cap or egress-block alerts
- Release gate auto-rollback fired
- Vector store health or retrieval-quality drop

## Done when

Each alert in `04-evaluation-operations/slo-budgets` links to a runbook here.
