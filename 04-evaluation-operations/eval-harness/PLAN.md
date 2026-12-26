# eval-harness

- **Plane:** D. Evaluation and operations
- **Architecture box:** Eval harness in CI (latency, accuracy, guardrail pass rate)
- **JD sources:** JD 1 and JD 3 (automated evaluations gating releases)

## Purpose

Run a fixed set of test cases against a prompt, model, or gateway version, and report quality, latency, and guardrail results. Its output is what the release gates read.

## Create here

- Golden datasets per use case, versioned, with expected behavior and labels.
- Runners: accuracy scoring (exact, rubric, or model-graded with a calibrated judge), latency measurement, guardrail pass rate.
- CI job that runs the suite on every change to a prompt, model route, or gateway code.
- Report format that the dashboards and release gates both read.

## Steps

1. Build the golden set for one use case first, with an owner who signs off on the labels.
2. Make the runner deterministic where possible, and record its version.
3. Calibrate any model-graded judge against human labels before trusting it.

## Done when

A prompt change that drops accuracy below threshold fails CI, and the report is visible on the quality dashboard.
