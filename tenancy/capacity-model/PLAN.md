# capacity-model

- **Overlay:** Tenancy

## Purpose

Decide whether a tenant runs on shared capacity or dedicated capacity, and record the rule for that choice.

## Create here

- Criteria for dedicated capacity (data class, contract, load).
- Shared-pool isolation: noisy-neighbor limits and per-tenant queues.
- Dedicated deployment template, through `04-evaluation-operations/iac-cicd`.

## Done when

A tenant can move from shared to dedicated capacity without changing its client code.
