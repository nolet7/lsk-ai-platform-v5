# secrets-kms

- **Plane:** E. Governance and compliance
- **Architecture box:** Secrets + KMS (Vault or cloud KMS; rotated keys)
- **JD sources:** JD 4 (sensitive-data security; Secrets + KMS row)

## Purpose

Hold every credential and encryption key, rotate them on a schedule, and keep them out of code, configs, prompts, and logs.

## Create here

- Vault or cloud KMS setup, with one path per environment and per service.
- Provider credentials, MCP connector credentials, and virtual-key signing keys, each with an owner.
- Rotation job and runbook for each secret type.
- Scanning rule in CI that fails the build when a secret pattern appears in a commit.

## Done when

No credential exists in the repo, rotation runs on schedule in a test environment, and a planted secret fails CI.
