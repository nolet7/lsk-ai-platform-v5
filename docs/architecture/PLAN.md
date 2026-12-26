# architecture

- **Plane:** Reference

## Purpose

Hold the authoritative architecture description: the planes, the request path, the agent path, and the tenancy overlay.

## Create here

- `platform-ai-architecture-v4-jd-aligned.html` (currently at repo root; move here when ready).
- `request-path.md`: the request path from the v4 diagram, with one sequence diagram for the LLM path and one for the agent path.
- `lifecycle.md`: the seven lifecycle stages (Idea, Register, Build, Evaluate, Deploy, Monitor, Retire) and which folder owns each stage.

## Steps

1. Keep the v4 HTML as the source of truth for the diagram.
2. Write the two markdown files so they match the diagram exactly. Any change to the diagram updates them in the same commit.

## Done when

Every box in the diagram can be found in this repo, and every folder here appears in the diagram.
