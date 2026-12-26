# LSK AI Platform v5: master plan

## Purpose

Build the AI platform described in `platform-ai-architecture-v4-jd-aligned.html`. The platform is a multi-provider LLM and MCP gateway, governed agent runtimes, self-service onboarding, release gates, and production operations. Governance sits under every plane.

## How this repo is laid out

Top-level folders follow the architecture planes. Each folder under a plane is one box from the diagram. Every folder has a `PLAN.md` that says what the folder is for, what to build in it, and when it is done.

| Folder | Plane or overlay | What it holds |
|---|---|---|
| `docs/` | Reference | Architecture, decision records, runbooks, JD mapping |
| `01-experience/` | A. Experience | Portal, SDK, registry, prompt studio, client apps, dashboards |
| `02-gateway-agents/` | B. Gateway and agents | LLM gateway, SSO, virtual keys, routing, cache, MCP gateway |
| `03-agents-safety-knowledge/` | C. Agents, safety, knowledge | Agent runtime, sandbox, guardrails, DLP/PHI, RAG, MCP servers |
| `04-evaluation-operations/` | D. Evaluation and operations | Eval harness, release gates, registries, telemetry, SLOs, IaC |
| `05-governance-compliance/` | E. Governance (underlies all planes) | Risk tiering, DPIA, audit evidence, secrets, retention, sensitive data |
| `06-training-optional/` | F. Training (optional, dashed in diagram) | Only built when a use case proves it needs fine-tuning |
| `tenancy/` | Overlay on every plane | Policy packs, quotas and spend caps, data class and keys, capacity |

## Build order

1. **Foundations:** `docs/adr` (record the vector-store and training decisions), `tenancy/`, and the `05-governance-compliance` policy skeleton. Governance starts here, not at the end.
2. **Request path:** `02-gateway-agents/llm-gateway`, `sso-entitlements`, `virtual-keys`, `routing-fallback`, `cache-budgets`. Add `03-agents-safety-knowledge/guardrails` at the same time, so the gateway never runs without input and output checks.
3. **Agent path:** `mcp-gateway`, `agent-runtime`, `sandbox`, `mcp-servers`, `rag-vector`.
4. **Release discipline:** `04-evaluation-operations` (eval harness, release gates, registries, OpenTelemetry, SLOs, IaC/CI-CD). Every change after this point goes through the gates.
5. **Self-service:** `01-experience` (developer portal, Python SDK, use-case registry, prompt studio, dashboards).
6. **Optional:** `06-training-optional`, only for a use case whose evals show a quality ceiling.

## Conventions

- Secrets come from Vault or cloud KMS. Never commit keys, tokens, or prompts that contain real data.
- The gateway is FastAPI with async I/O. Other services are async Python unless a folder's PLAN says otherwise.
- Each interface (retrieval, provider, connector) is defined once and has a test suite that runs against every implementation.
- When a folder's code changes shape, update its `PLAN.md` in the same change.

## Status

Scaffold only. No code exists yet. The architecture HTML is at the repo root, untouched.
