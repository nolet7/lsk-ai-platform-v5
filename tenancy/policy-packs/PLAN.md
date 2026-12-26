# policy-packs

- **Overlay:** Tenancy

## Purpose

Bundles of rules (guardrail strictness, allowed models, tool permissions, retention) applied to a tenant or business unit as one unit.

## Create here

- Pack definitions in config, versioned, with an owner.
- Pack-to-plane mapping: which component reads which setting.

## Done when

Changing one pack changes behavior in the gateway, guardrails, and MCP gateway together, and the change is in the audit log.
