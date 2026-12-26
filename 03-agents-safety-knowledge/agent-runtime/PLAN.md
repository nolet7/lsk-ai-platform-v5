# agent-runtime

- **Plane:** C. Agents, safety, and knowledge
- **Architecture box:** Agent runtime (LangGraph, stateful, HITL and tool policy)
- **JD sources:** JD 1 (agent runtime with guardrails and execution patterns), JD 2 (execution patterns, isolation, safety standards)

## Purpose

Run multi-step agents that keep state, call tools through the MCP gateway, and pause for a human before any write.

## Create here

- LangGraph graphs for the agent patterns the platform supports (for example, ReAct-style tool loop and plan-then-act).
- Tool policy: which tools each agent may call, and which need approval.
- HITL node: pauses the graph, sends the proposed write for approval, and resumes or aborts on the answer.
- Checkpoint store for resuming runs after a restart.

## Steps

1. Build one read-only agent with a single tool through `mcp-gateway`.
2. Add checkpointing, then the HITL node, then a write tool.
3. Cap steps and wall-clock time per run.

## Depends on

`02-gateway-agents/mcp-gateway`, `sandbox`, `guardrails`, `rag-vector`.

## Done when

A write action pauses for approval, a rejected approval leaves no side effect, and a run survives a process restart.
