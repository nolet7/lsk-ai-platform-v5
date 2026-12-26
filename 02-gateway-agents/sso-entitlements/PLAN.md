# sso-entitlements

- **Plane:** B. Gateway and agents
- **Architecture box:** SSO + entitlements (Okta, Entra ID; per-group model access)
- **JD sources:** JD 1 (SSO and per-group model entitlements)

## Purpose

Know who the caller is and which models their group may use.

## Create here

- OIDC validation for Okta and Entra ID tokens (issuer, audience, expiry, signature via JWKS).
- Group-to-model mapping: a policy file or table that says which groups can call which models.
- Entitlement check function used by the gateway middleware.

## Steps

1. Validate tokens against the issuer's JWKS, with cached keys and a refresh path.
2. Keep the group-to-model mapping in config under version control, reviewed like code.
3. Deny by default: a model not explicitly granted to a group is refused.

## Done when

Two users in different groups get different model lists, and an expired or wrong-audience token is refused.
