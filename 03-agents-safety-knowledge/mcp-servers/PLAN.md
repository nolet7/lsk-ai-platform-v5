# mcp-servers

- **Plane:** C. Agents, safety, and knowledge
- **Architecture box:** MCP servers (SAP, ServiceNow, Databricks, internal APIs)
- **JD sources:** JD 1 (connectors to enterprise systems)

## Purpose

The connectors agents use to reach enterprise systems. Each server exposes a narrow set of tools, and all access goes through `02-gateway-agents/mcp-gateway`.

## Create here

- `sap/`, `servicenow/`, `databricks/`, `internal-apis/`: one folder per connector, each with its own plan.
- Shared template for a connector: tool list with read and write marked, input schemas, auth via the platform's secrets store, and error mapping.

## Rules

- Start each connector with read-only tools. Add write tools only after the gateway audit is working.
- Connectors hold no credentials in code. They read them from `05-governance-compliance/secrets-kms`.
- Each connector lists its tools in the gateway registry before it can be called.

## Done when

Each connector passes its contract tests, and every tool call shows up in the gateway audit log.
