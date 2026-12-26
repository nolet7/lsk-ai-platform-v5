# tenancy (overlay on every plane)

## Purpose

The rules that apply to every plane: which policy pack a tenant gets, what quotas and spend caps it has, which data class and keys its data uses, and whether it runs on shared or dedicated capacity.

## Components

- `policy-packs/`: policy bundles applied per tenant or business unit
- `quotas-spend-caps/`: limits per tenant, team, and key
- `data-class-keys/`: data class per tenant, and the key each class is encrypted with
- `capacity-model/`: shared or dedicated capacity, and the rule for choosing

## Rule

Every request, trace, cache entry, vector chunk, and audit event carries a tenant id. A component that cannot tag its data by tenant is not allowed on the request path.

## Done when

A new tenant is created from one definition, and each plane applies that tenant's policy, quotas, and keys without per-plane setup.
