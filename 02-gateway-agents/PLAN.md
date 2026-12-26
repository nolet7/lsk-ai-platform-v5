# 02-gateway-agents (Plane B)

## Purpose

The request path. Every model call and every tool call goes through this plane, which checks identity, permission, budget, and cache before any provider sees the request.

## Components

- `llm-gateway/`: FastAPI, async, streaming responses
- `sso-entitlements/`: Okta and Entra ID login, per-group model access
- `virtual-keys/`: keys per team and per app, with rate limits and spend caps
- `routing-fallback/`: Bedrock or Foundry as primary; OpenAI and Anthropic direct APIs as candidate fallbacks (order decided in ADR 0005)
- `cache-budgets/`: tenant-scoped response cache and token budgets
- `mcp-gateway/`: tool discovery, permission checks, and audit logs for MCP servers

## Order inside the plane

Identity, then keys, then budget and cache, then routing, then the response stream. The MCP gateway runs the same checks for tool calls.

## Boundary

Nothing bypasses this plane. Direct provider SDK calls in other folders are a defect.

## Done when

A request with no valid SSO token, no entitlement, or an exhausted budget is refused here, and the refusal is logged.
