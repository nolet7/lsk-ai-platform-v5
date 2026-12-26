# retention-hold

- **Plane:** E. Governance and compliance
- **Architecture box:** Retention + hold (legal hold, deletion, tenant exit rules)
- **JD sources:** JD 4 (regulated setting). The tenancy overlay also applies.

## Purpose

Decide how long each kind of data is kept, pause deletion when a legal hold applies, and define what happens to a tenant's data when it leaves.

## Create here

- Retention schedule per data class: logs, traces, prompts, cache, vector chunks, eval datasets.
- Legal hold: a flag that blocks deletion across all stores for a named matter.
- Deletion job that respects holds and writes its own audit event.
- Tenant exit procedure: export, delete, and certificate of deletion.

## Done when

A held record survives the retention job, and a tenant exit removes its data from every store listed here.
