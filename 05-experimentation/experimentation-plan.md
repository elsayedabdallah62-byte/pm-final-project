# Experimentation Plan

> **Module 5 · ★ Deliverable 5.** Repo file `05-experimentation/experimentation-plan.md` — part of your submission.
> Do the lab in the **Module 5 · Exercise Guide** (linked from the Module 5 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It becomes the **Experimentation Plan** slide of your Module 6 final deck.

## Overview

_A high-level validation strategy to test your hypothesis before full-scale development._

_____

## What you're testing

| Element | Detail |
|---|---|
| Hypothesis under test | _____ |
| Experiment design (A/B, etc.) | _____ |
| Primary metric | _____ |
| Guardrail metric | _____ |
| Decision rule (ship / kill / pivot) | _____ |

## Findings & decision _(after running it)_

_____
# A/B Experiment Brief, RouteLogic (B2B)

## Parameters
| Parameter | Decision |
|---|---|
| Feature under test | B1 – One-Click Compliance Checklist |
| Persona | Frontline Fleet Coordinator |
| Expected outcome | Faster compliance and dispatch workflows with fewer manual steps, targeting a 30% reduction in average daily dispatch workflow completion time |
| Primary success metric | Average daily dispatch workflow completion time |
| Baseline rate | Full dispatch workflow baseline to be confirmed. Current compliance step: 14.6 minutes. |
| Guardrail metric | Compliance checklist accuracy (%) = Correctly completed checklists / Total evaluated checklists × 100 |
| Guardrail boundary | Any decline below baseline compliance checklist accuracy |
| Second guardrail | On-time delivery rate must not decline compared to baseline. |
| Target improvement | 30% relative reduction |
| Minimum Detectable Effect | 20% relative reduction |
| Sample size per arm | TBD – requires baseline mean, standard deviation, eligible coordinator volume, randomization unit, and an 80% statistical power calculation |
| Traffic split | 50% Control / 50% Variant |
| Test duration | 4 weeks (28 days) |
| Significance threshold | Two-sided p < 0.05; statistical power: 80% |

## Additional measurement metrics

- **Secondary metric:** Average compliance checklist completion time (baseline: 14.6 minutes).
- **Diagnostic metric:** Number of manual steps per compliance checklist.
- **Measurement protocol:** Define consistent start and end events for both time-based metrics before launch. Independently validate checklist accuracy against applicable compliance requirements.

## Control vs. Variant
- **Control (A):** The existing manual compliance checklist and dispatch workflow, where coordinators complete multiple steps manually. The compliance step currently takes an average of 14.6 minutes.
- **Variant (B):** Introduce the B1 – One-Click Compliance Checklist, replacing the existing manual compliance step with a smart pre-filled checklist that allows coordinators to review, validate, correct, and submit compliance information with fewer manual steps.
- **Held constant (isolation check):** Both groups will use the same app version, route optimization engine, dispatch rules, compliance requirements, notifications, onboarding, user permissions, and support processes. Only the compliance checklist experience will change.

## Hypothesis

I believe that the **B1 – One-Click Compliance Checklist** for the **Frontline Fleet Coordinator** will result in faster compliance and dispatch workflows with fewer manual steps, as measured by a **30% reduction in average daily dispatch workflow completion time** within **4 weeks (28 days)**.

We will protect compliance checklist accuracy throughout the test and monitor on-time delivery rates, with no decline compared to their respective baselines.

## Shipping criteria

- **SHIP:** Ship if average daily dispatch workflow completion time decreases by at least 20% relative to Control, with two-sided p < 0.05, and both guardrails are reliably demonstrated to be maintained or improved.
- **ITERATE:** Iterate if the improvement is statistically significant and greater than 0% but below 20%, provided both guardrails are maintained.
- **KILL:** Reject the current variant if conclusive evidence demonstrates harm to the primary metric, rules out a positive improvement, or demonstrates a decline in compliance checklist accuracy.
- **INCONCLUSIVE / INVESTIGATE:** Do not ship if the required sample size is not reached, the primary result is inconclusive, either guardrail cannot be reliably validated, or on-time delivery deteriorates. Investigate any safety or data-quality concerns.
- **Read date:** The final analysis is scheduled for the end of the 28-day test. No interim efficacy results will be used for shipping decisions. Compliance safety and data quality may be monitored throughout.

## Pre-launch requirements and pressure-test outcome

**Conditional GO for the experiment design; HOLD actual launch until the following requirements are resolved.**

- Confirm the full dispatch workflow baseline mean and standard deviation. The 14.6-minute baseline applies only to the compliance step.
- Establish baseline accuracy and on-time delivery rates, measurement definitions, and statistical guardrail validation methods. A non-significant decline is not proof of maintained accuracy.
- Confirm eligible coordinator counts and daily workflow volume across the three pilot accounts.
- Prefer consistent coordinator-level randomization if contamination can be prevented; otherwise reassess account-level randomization feasibility given only three accounts. Account for repeated workflows and clustering in the analysis and sample-size calculation.
- Calculate sample size for the continuous time metric at 80% power and 5% significance; the builder's percentage-rate calculator is not suitable for this metric.
- Confirm that the required sample can be reached in 28 days; otherwise revise the design or duration before launch. Fix the start and final read dates before activation.
- Keep B3 (Shift Handoff Wizard), B5 (Step Progress Indicator), and other feature changes outside this experiment.

The 30% target remains the expected improvement; the 20% MDE is the planned detectable effect and minimum observed shipping threshold, not proof that the true improvement is at least 20%. No missing numerical values have been assumed.
