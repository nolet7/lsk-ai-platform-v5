# python-sdk

- **Plane:** A. Experience
- **Architecture box:** Python SDK (streaming SSE and WS, typed versioned API)
- **JD sources:** JD 3 (developer-facing APIs and SDKs), JD 4 (streaming on async Python)

## Purpose

One typed client for the gateway, so application teams do not write raw HTTP calls or handle streaming themselves.

## Create here

- Client with sync and async entry points.
- Streaming helpers for SSE and WebSocket that yield tokens and tool events.
- Models for requests and responses, generated from the gateway's OpenAPI schema.
- Versioned API surface (for example `v1`), with a deprecation policy in the README.

## Steps

1. Generate the models from the gateway schema so they cannot drift.
2. Write contract tests that run the SDK against the gateway in CI.
3. Publish a version only after the eval harness passes on the gateway version it targets.

## Done when

A new app streams a response in under ten lines of code, and the contract tests pass against the current gateway.
