# adr

- **Plane:** Reference

## Purpose

Record why significant decisions were made, so later changes start from the reasoning, not from guesses.

## Create here

Numbered records in the format `NNNN-short-title.md` with: Context, Decision, Alternatives, Consequences.

## First records to write

1. `0001-vector-store.md`: pgvector in production, ChromaDB in development, both behind the retrieval interface (see `03-agents-safety-knowledge/rag-vector`).
2. `0002-optional-training-plane.md`: excluded by default. Enabled per use case after evals show a quality ceiling.
3. `0003-gateway-framework.md`: FastAPI with async I/O and streaming, and why.
4. `0004-agent-framework.md`: LangGraph for stateful agents with HITL gates.
5. `0005-multi-provider-routing.md`: Bedrock and Azure AI Foundry as primary paths, direct APIs as fallbacks, and the circuit-breaker rule.

## Done when

Every decision that changes a box in the diagram has a record here.
