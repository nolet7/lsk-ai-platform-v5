# databricks

- **Plane:** C. Agents, safety, and knowledge
- **Architecture box:** MCP servers (Databricks)
- **JD sources:** JD 1 (connector to Databricks)

## Purpose

MCP connector for data stored in Databricks, starting with read-only SQL over approved tables.

## Create here

- Tool definitions: list approved tables, run a parameterized read query, fetch a table schema.
- Service principal auth, with credentials from the secrets store.
- A table allow-list in config, reviewed like code.

## Rules

- Only parameterized queries against allow-listed tables. No free-form SQL from the model.
- Row limits and query timeouts on every call.

## Done when

Queries outside the allow-list are refused, and row and time limits are enforced in tests.
