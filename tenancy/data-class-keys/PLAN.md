# data-class-keys

- **Overlay:** Tenancy

## Purpose

Assign each tenant's data a class (for example general, personal, PHI) and a key, so the class decides the controls.

## Create here

- Class definitions and the controls each class requires.
- Key per tenant and class, held in `05-governance-compliance/secrets-kms`.

## Done when

Data of two classes in one tenant is encrypted with two different keys, and a PHI-class write without the PHI controls is refused.
