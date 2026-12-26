# internal-apis

- **Plane:** C. Agents, safety, and knowledge
- **Architecture box:** MCP servers (internal APIs)
- **JD sources:** JD 1 (connectors to internal APIs)

## Purpose

MCP connector template for the company's own REST APIs. Teams wrap an existing endpoint here, so agents can call it through the same path as every other tool.

## Create here

- A generator or template that turns an OpenAPI spec into MCP tool definitions, limited to the operations marked as agent-safe.
- Auth pass-through: the caller's identity is forwarded, not a shared service account, where the API supports it.
- Contract tests generated from the same spec.

## Rules

- Only operations explicitly marked agent-safe are exposed.
- Each operation is classified read or write, and write operations need HITL.

## Done when

A new internal endpoint can be exposed as an MCP tool by adding a spec annotation and running the generator.
