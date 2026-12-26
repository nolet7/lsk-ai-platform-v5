# servicenow

- **Plane:** C. Agents, safety, and knowledge
- **Architecture box:** MCP servers (ServiceNow)
- **JD sources:** JD 1 (connector to ServiceNow)

## Purpose

MCP connector for ServiceNow records, starting with read access to tickets and catalog items.

## Create here

- Tool definitions for reading incidents, requests, and knowledge articles.
- OAuth client for ServiceNow, with credentials from the secrets store.
- Contract tests against a developer instance or recorded responses.

## Steps

1. Read-only tools first: look up a ticket and search knowledge articles.
2. Write tools (create ticket, update ticket) only behind HITL approval.

## Done when

Read tools pass contract tests, and a ticket-creating write requires approval and appears in the audit log.
