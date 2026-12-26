# audit-evidence

- **Plane:** E. Governance and compliance
- **Architecture box:** Audit evidence (immutable store; tool calls and decisions)
- **JD sources:** JD 1 (MCP audit logs), JD 4 (regulated setting)

## Purpose

A tamper-evident record of tool calls, guardrail decisions, gate decisions, and prompt promotions, that an auditor can trust.

## Create here

- Append-only store with write-once retention (for example object lock or a WORM bucket).
- Event schema shared by the gateway, MCP gateway, guardrails, and release gates.
- Hash chaining or periodic signed digests, so gaps are detectable.
- Query interface for auditors, scoped by use case and date range.

## Rules

- Log decisions and identifiers, not raw prompts or PII.
- Writes never block a user request silently. If the audit write fails, the request is refused.

## Done when

An auditor can reconstruct, for one date and use case, every tool call, guardrail verdict, and gate decision, and a deleted record is detectable.
