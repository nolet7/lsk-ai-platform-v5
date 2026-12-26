# 01-experience (Plane A)

## Purpose

The surfaces people use: developer self-service, the SDK, the use-case registry, prompt authoring, client apps, and adoption dashboards. Nothing here calls a model provider directly. Everything goes through the gateway in `02-gateway-agents`.

## Components

- `developer-portal/`: self-service onboarding, templates, connectors
- `python-sdk/`: streaming (SSE and WebSocket), typed and versioned API
- `use-case-registry/`: owner, tier, status, lifecycle
- `prompt-studio/`: versioned prompts with review and rollback
- `client-apps/`: chat, Slack, and API clients, internal and customer-facing
- `adoption-dashboards/`: usage, cost, and quality per business unit

## Boundary

This plane calls the gateway's public API only. It never holds provider keys.

## Done when

A team can onboard a use case, get a key, call the SDK, and see its usage and cost without filing a ticket.
