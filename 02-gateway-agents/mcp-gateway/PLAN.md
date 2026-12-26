# mcp-gateway

- **Plane:** B. Gateway and agents
- **Architecture box:** MCP gateway (discovery, permissions, audit logs)
- **JD sources:** JD 1 (MCP gateway with tool discovery, permissions, audit logs)

## Purpose

The only route from an agent to an MCP server. It shows which tools exist, checks whether this caller may use each tool, and logs every call.

## Create here

- Discovery: a registry of MCP servers and their tools, with owners and tiers.
- Permission check: per caller, per tool, per action (read or write). Write actions require HITL approval from `03-agents-safety-knowledge/agent-runtime`.
- Audit log: caller, tool, arguments hash, result status, decision, timestamp, written to `05-governance-compliance/audit-evidence`.

## Steps

1. Build the registry and discovery first, read-only.
2. Add permission checks with deny by default.
3. Add audit events before enabling any write tool.

## Depends on

`sso-entitlements` for caller identity. Consumed by `03-agents-safety-knowledge/agent-runtime`.

## Done when

An agent cannot call a tool it was not granted, every allowed and denied call appears in the audit store, and a write tool cannot run without approval.
