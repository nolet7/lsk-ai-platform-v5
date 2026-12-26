# llm-gateway

- **Plane:** B. Gateway and agents
- **Architecture box:** LLM gateway (FastAPI, async, streaming responses)
- **JD sources:** JD 1 (gateway), JD 4 (streaming responses on async Python)

## Purpose

The single HTTP entry point for model calls. It runs the request path in order and streams the response back.

## Create here

- App entry point and route definitions for chat completion and embeddings.
- Middleware chain: auth, entitlement, rate limit, spend cap, cache, guardrails in, routing, guardrails out.
- Streaming endpoint over SSE, and a WebSocket endpoint for clients that need it.
- OpenAPI schema, exported for the SDK to generate from.

## Steps

1. Write the request-path middleware as ordered, individually testable steps.
2. Add streaming before optimizing anything else.
3. Fail closed: if a guardrail or budget check errors, the request is refused, not passed through.
4. Emit one trace span per hop (see `04-evaluation-operations/opentelemetry`).

## Depends on

`sso-entitlements`, `virtual-keys`, `cache-budgets`, `routing-fallback`, `guardrails`.

## Done when

A streamed response from a real provider comes back through every middleware step, and each refusal path has a test.
