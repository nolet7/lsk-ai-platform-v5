# sensitive-data

- **Plane:** E. Governance and compliance
- **Architecture box:** Sensitive data (HIPAA-ready PHI; residency, access)
- **JD sources:** JD 4 (sensitive-data security in a regulated setting)

## Purpose

The policy for PHI and other sensitive data: where it may be stored, who may access it, and which controls apply. `03-agents-safety-knowledge/dlp-phi` enforces these rules at runtime.

## Create here

- Data classification: what counts as PHI, personal, and internal data.
- Residency rules: which regions each class may be stored and processed in.
- Access policy: role-based, with access logs.
- Mapping from each rule to the component that enforces it.

## Note

This is a design of controls, not a HIPAA compliance assessment. A qualified compliance review is needed before any PHI workload goes live.

## Done when

Every data class has a residency rule, an access rule, and an enforcing component, and the compliance review is scheduled.
