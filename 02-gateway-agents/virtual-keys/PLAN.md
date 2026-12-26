# virtual-keys

- **Plane:** B. Gateway and agents
- **Architecture box:** Virtual keys (rate limits, spend caps, per team and per app)
- **JD sources:** JD 1 (virtual keys, cost attribution), JD 3 (virtual keys, rate limits, spend caps)

## Purpose

Give each team and app its own key, so usage can be limited, billed, and revoked without touching provider credentials.

## Create here

- Key issuance and storage: keys are hashed at rest and shown once at creation.
- Per-key limits: requests per minute, tokens per day, spend cap per month.
- Tags on every key: team, app, business unit, use-case id. These tags drive cost attribution.
- Revocation endpoint with immediate effect.

## Steps

1. Store only hashes of keys.
2. Enforce limits in a shared store so every gateway replica sees the same counts.
3. Emit the tags with every request's trace and cost record.

## Done when

A revoked key is refused within seconds, and a team's spend in the dashboards matches the sum of its keys.
