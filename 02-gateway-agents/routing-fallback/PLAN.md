# routing-fallback

- **Plane:** B. Gateway and agents
- **Architecture box:** Routing + fallback (Bedrock, Foundry, OpenAI, Anthropic)
- **JD sources:** JD 1 (multi-provider routing), JD 3 (resilient fallback across vendors)

## Purpose

Send each request to the right provider, and move it to a fallback when the primary fails, without the caller noticing.

## Create here

- Provider adapters: one per provider (Bedrock, Azure AI Foundry, OpenAI, Anthropic), each implementing the same interface.
- Routing table: model alias to primary provider and ordered fallbacks. The v4 diagram fixes Bedrock or Foundry as primary but not the fallback order, so decide it in ADR 0005.
- Circuit breaker per provider: opens on error rate or latency, half-opens to probe.

## Steps

1. Define the provider interface first, with a fake provider for tests.
2. Build one real adapter (Bedrock) and test it end to end.
3. Add the circuit breaker, then the other adapters.
4. Log which provider served each request, so fallback use is visible on the dashboards.

## Done when

Killing the primary provider in a test environment moves traffic to the fallback within the SLO, and the switch appears in the logs.
