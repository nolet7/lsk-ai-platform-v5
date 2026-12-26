# 03-agents-safety-knowledge (Plane C)

## Purpose

Where agents run and where data comes in and goes out. The agent runtime calls tools, the sandbox runs generated code, guardrails and DLP inspect every prompt and response, RAG supplies grounded context, and MCP servers connect to enterprise systems.

## Components

- `agent-runtime/`: LangGraph, stateful, with HITL and tool policy
- `sandbox/`: no egress, time cap, runs generated code
- `guardrails/`: prompt injection and PII checks, in and out, fail closed
- `dlp-phi/`: redact and tokenize sensitive data for healthcare workloads
- `rag-vector/`: pgvector or Chroma behind one retrieval interface, hybrid search and rerank
- `mcp-servers/`: connectors to SAP, ServiceNow, Databricks, and internal APIs

## Boundary

Tool calls leave this plane only through `02-gateway-agents/mcp-gateway`. Model calls leave only through `llm-gateway`.

## Done when

An agent can answer from RAG and call one connector, with guardrails on both sides, a sandbox for any generated code, and HITL on every write.
