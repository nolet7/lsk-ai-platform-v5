# iac-cicd

- **Plane:** D. Evaluation and operations
- **Architecture box:** IaC + CI/CD (Terraform, GitHub, Argo CD GitOps)
- **JD sources:** JD 1 (IaC for all infrastructure; multi-environment CI/CD)

## Purpose

Every piece of infrastructure is defined in code, built and tested in CI, and deployed to each environment through Git.

## Create here

- `terraform/`: modules for the cluster, databases, networking, and secrets wiring, with one state per environment.
- `.github/workflows/`: lint, test, eval gate, image build, and plan on pull request.
- `gitops/`: Argo CD application definitions, one per environment, synced from Git.

## Rules

- No manual changes in any environment. Drift is corrected by Git.
- Each environment has its own state and its own approval.

## Done when

A change merged to main reaches staging through Git alone, and a manual edit in the cluster is reverted by Argo CD.
