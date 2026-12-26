# 04-evaluation-operations (Plane D)

## Purpose

Decide whether a change is safe to ship, ship it in stages, watch it in production, and respond when it breaks. This plane is what makes "automated evaluations gate releases" true.

## Components

- `eval-harness/`: latency, accuracy, and guardrail pass rate, run in CI
- `release-gates/`: canary, auto-rollback, multi-environment promotion
- `model-prompt-registry/`: model and prompt versions, owners, approved models
- `opentelemetry/`: traces across every hop
- `slo-budgets/`: SLOs, burn-rate alerts, on-call links
- `iac-cicd/`: Terraform, GitHub Actions, Argo CD (GitOps)

## Order

Harness first, since gates depend on it. Then the registry, telemetry, SLOs, and IaC. Gates are the last piece wired in, once the signals they read exist.

## Done when

A change that lowers quality, raises latency, or fails a guardrail is stopped before production, and a bad canary rolls itself back.
