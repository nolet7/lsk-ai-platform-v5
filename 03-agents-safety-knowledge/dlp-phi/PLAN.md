# dlp-phi

- **Plane:** C. Agents, safety, and knowledge
- **Architecture box:** DLP + PHI controls (redact, tokenize; healthcare-ready)
- **JD sources:** JD 4 (sensitive-data security in a regulated healthcare setting)

## Purpose

Enforce data loss prevention and protected health information rules at runtime: redact what must not reach a model, and tokenize what must be reversible for an authorized user.

## Create here

- Detectors for PHI and sensitive identifiers.
- Redaction: replace values before the provider call.
- Tokenization: replace values with tokens, and resolve tokens only for authorized callers, with the mapping held in `05-governance-compliance/secrets-kms`.
- Rules tied to data class (see `tenancy/data-class-keys`).

## Steps

1. Define the data classes and which may leave the tenant boundary.
2. Build redaction first, since it is one-way and safe.
3. Add tokenization only with the key and access model signed off.

## Note

This folder is runtime enforcement. `05-governance-compliance/sensitive-data` holds the policy (residency, access, retention) that these rules implement. This is not a HIPAA compliance assessment.

## Done when

A test record with PHI reaches the model redacted, and a tokenized value is only resolved by an authorized caller.
