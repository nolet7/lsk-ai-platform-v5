# rag-vector

- **Plane:** C. Agents, safety, and knowledge
- **Architecture box:** RAG + vector DB (pgvector or Chroma; hybrid search and rerank)
- **JD sources:** JD 4 (RAG pipelines and vector databases)

## Purpose

Retrieve grounded context for a question. The retrieval code talks to one interface, so the vector store is a configuration choice.

## Create here

- `interface/`: the retrieval contract (index, query, delete, filter by tenant and access).
- `adapters/pgvector/`: production store, with HNSW indexes and SQL filters for access control.
- `adapters/chroma/`: development store, with access filtering done in the application.
- `ingest/`: chunking, embedding, and the ingest job.
- `rerank/`: reranker step after hybrid (keyword plus vector) search.

## Steps

1. Write the interface and a test suite that every adapter must pass.
2. Build the pgvector adapter for production and Chroma for development.
3. Enforce tenant and document-level access on every query, not only in the UI.

## Decision

Planned as `docs/adr/0001-vector-store.md` (not yet written): pgvector in production, Chroma in development.

## Done when

The same test suite passes on both adapters, and a query from one tenant never returns another tenant's chunks.
