# cache-budgets

- **Plane:** B. Gateway and agents
- **Architecture box:** Cache + budgets (response caching, token budgets)
- **JD sources:** JD 3 (response caching and token budgeting), JD 1 (spend caps)

## Purpose

Avoid paying twice for the same answer, and stop a single request from using more tokens than its budget allows.

## Create here

- Response cache keyed by tenant, model, prompt version, and a normalized request hash. Tenant scoping is mandatory.
- Token budget check: estimated input tokens plus max output tokens, checked before the provider call.
- Cache policy: which use cases may cache, and for how long. Use cases with personal data default to no cache.

## Steps

1. Scope every cache key by tenant so one tenant can never read another's answer.
2. Estimate tokens before the call and refuse over-budget requests with a clear error.
3. Record cache hit rate and tokens saved per use case.

## Done when

A repeated request returns from cache, a cross-tenant lookup returns a miss, and an over-budget request is refused before any provider call.
