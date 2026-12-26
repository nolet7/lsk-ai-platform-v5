# quotas-spend-caps

- **Overlay:** Tenancy

## Purpose

Set and enforce limits at tenant, team, and key level: requests, tokens, and monthly spend.

## Create here

- Limit definitions per level, with the rule for which limit wins when several apply.
- Alerts at 80 and 100 percent of each cap.

## Done when

A key that hits its cap is refused, a team's total across its keys is enforced, and both alerts fire in a test.
