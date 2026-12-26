# dataset-versioning

- **Plane:** F. Training (optional)
- **Architecture box:** Dataset versioning (golden and training sets, lineage, licenses)

## Purpose

Version every dataset used for evaluation or training, and record where it came from and what license it carries.

## Create here

- Dataset versions with content hashes, source, and license.
- Lineage: which training run and eval run used which version.
- Separation: eval (golden) sets and training sets are stored apart, so no eval item is trained on.

## Done when

Any training run can name its exact dataset version and license, and an eval item found in a training set fails the check.
