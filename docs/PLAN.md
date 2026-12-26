# docs

## Purpose

Everything a reader needs to understand the platform without reading code: the architecture, the decisions behind it, the operational runbooks, and how the design maps to the job descriptions.

## Create here

- `architecture/`: the diagram and the request-path description. Move `platform-ai-architecture-v4-jd-aligned.html` here once nothing else depends on its current path, and update the links that point to it.
- `adr/`: one numbered decision record per significant choice.
- `runbooks/`: one runbook per on-call scenario, written before the service goes live.
- `jd-alignment/`: the requirement-to-component table, kept current as components change.

## Done when

A new engineer can read this folder and the root `PLAN.md` and know what to build next and why.
