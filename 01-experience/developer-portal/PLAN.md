# developer-portal

- **Plane:** A. Experience
- **Architecture box:** Developer portal (self-service onboarding, templates, connectors)
- **JD sources:** JD 2 (self-service onboarding, reusable infrastructure)

## Purpose

Let a team go from "we want an AI feature" to a working key, a project template, and connector access without a platform engineer in the loop.

## Create here

- Onboarding flow: register the use case, request a virtual key, pick a template.
- Template catalog: starter projects for chat, RAG, and agent use cases, each with the SDK wired in.
- Connector catalog: which MCP servers a team can request, and the approval path for each.

## Steps

1. Depend on `use-case-registry` for the record that every key and template is tied to.
2. Build the key request so it calls `02-gateway-agents/virtual-keys`.
3. Ship one template end to end before adding more.

## Done when

A new team completes onboarding in under a day with no manual steps beyond approvals.
