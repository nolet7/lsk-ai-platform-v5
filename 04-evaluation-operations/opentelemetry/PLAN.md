# opentelemetry

- **Plane:** D. Evaluation and operations
- **Architecture box:** OpenTelemetry (traces across hops; Prometheus, Grafana)
- **JD sources:** JD 1 (OpenTelemetry tracing and dashboards)

## Purpose

One trace ID follows a request from the client through the gateway, guardrails, routing, MCP calls, and sandbox runs, so any slow or failed hop can be found.

## Create here

- Instrumentation config: gateway, agent runtime, MCP gateway, and sandbox emit spans with the same trace ID.
- Required attributes on every span: tenant, use case, virtual key tag, provider, model version.
- Collector config and exporters to the tracing backend, plus Prometheus metrics and Grafana dashboards.

## Rules

- Never put prompt text or PII in span attributes. Use hashes or ids.

## Done when

One request through an agent shows as a single trace across every hop, with the attributes listed above.
