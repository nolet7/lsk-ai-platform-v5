# sap

- **Plane:** C. Agents, safety, and knowledge
- **Architecture box:** MCP servers (SAP)
- **JD sources:** JD 1 (connector to SAP)

## Purpose

MCP connector for the SAP systems a use case needs, starting with read access to business data.

## Create here

- Tool definitions for the agreed read queries, each with an input schema.
- Auth to SAP through a technical user whose credentials come from the secrets store.
- Contract tests against a sandbox SAP instance or recorded responses.

## Steps

1. Agree the first read-only use case with its owner, and record it in the use-case registry.
2. Build the read tools, then the contract tests.
3. Add write tools only after HITL and audit are proven on other connectors.

## Done when

The agreed read tools pass their contract tests and show in the gateway audit log.
