# guardrails

- **Plane:** C. Agents, safety, and knowledge
- **Architecture box:** Guardrails (prompt injection, PII; in and out; fail closed)
- **JD sources:** JD 1 and JD 2 (agent runtime with guardrails), JD 4 (sensitive-data security)

## Purpose

Inspect what goes into a model and what comes out of it. Block prompt injection and PII leaks, and refuse when a check cannot run.

## Create here

- Input checks: prompt-injection detection, PII detection, policy rules per use case.
- Output checks: PII in responses, unsafe content, and policy violations.
- Policy config per use case and per risk tier.
- Decision log: each check, its verdict, and its version.

## Steps

1. Start with rule-based checks and a labeled test set of injection and PII examples.
2. Add model-based classifiers only after the rule set is measured by the eval harness.
3. Fail closed: a check error blocks the request and is logged.

## Done when

The labeled test set passes at the agreed thresholds, and a forced check failure blocks the request instead of passing it.
