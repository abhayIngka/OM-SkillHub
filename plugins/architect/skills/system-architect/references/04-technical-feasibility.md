# 04. Technical feasibility

- **Purpose:** Determine whether there is a supported path within the stated constraints.
- **Required inputs:** Desired behavior, constraints, dependencies, known capacity, quality targets and uncertainties.
- **Prerequisites:** Identify the current or proposed boundary and separate [binding NFRs](03-nfr-definition.md) from estimates. Check for existing decisions or experiments.
- **Output:** [Feasibility assessment](../assets/feasibility-template.md).

## Evidence to inspect

Use [discovery](discovery.md) on dependency specifications, confirmed quotas, connectivity and environment records, support and licensing terms, skills evidence, approved budgets, migration windows and prior experiments.

## Open questions to ask when unanswered

- Which hard constraint or dependency still needs evidence?
- Do quotas, network connectivity, available skills, licensing, budget or migration windows limit a viable path?
- What measured result would establish feasibility, and what timebox is available to obtain it?

## Actions

1. List hard limits on data location, compatibility, capacity, support, cost and delivery. For each, name the evidence that would prove fit. Never infer available staff or deadlines.
2. Map dependencies and their failure effects. Check access, external quotas, migration sequencing, operational skills and reversibility. Identify single dependencies that could invalidate the approach.
3. Compare the required envelope with observed limits. Show units, cited inputs, calculations and headroom. Treat a vendor claim or an untested extrapolation as such.
4. For each decision-changing unknown propose a time-bounded experiment: hypothesis, isolated inputs, timebox, method, metric, threshold, pass/fail actions and what to do if inconclusive. Request missing limits or success criteria rather than inventing values. Do not run the experiment or imply results.
5. Record delivery risks, impact, mitigation, residual risk and the next evidence needed. Trace affected requirements.

## Diagrams and schemas to create or update

For disputed areas, [catalogue](mermaid-lifecycle.md) candidate integration, failure or migration flows separately as **Proposed** options. Show the tested boundary, observation point and decision branch. Do not promote a candidate to target architecture.

## Validation

Recalculate comparisons from cited inputs. Check that the experiment distinguishes the options and that each depicted outcome has an observable pass, fail or inconclusive action.

**Decisions:** Issue a [Feasible, Conditional or Blocked verdict](definitions.md) with reasons, conditions and what could reverse it. A score cannot override a hard constraint.

**Evidence:** Link constraint sources, observed measurements, calculations and experiment results if supplied. Distinguish a proposed test from a completed one.

## Exit criteria

Every critical dependency has a supported path or a registered uncertainty and test. The verdict and the disposition of each candidate flow follow from evidence.

**Template completion check:** the verdict follows from evidence, options stay distinct from target views, and each decisive uncertainty has a bounded experiment or an explicit blocker.

**Blocked path:** If no path satisfies a hard limit, explain the conflict and route any scope change to the Product Owner. Do not relax the limit yourself.

**Next:** In a full workflow, [compare viable technologies](05-technology-evaluation.md) only within the feasible envelope.

For any page or child page use [Confluence publishing](confluence-publishing.md).
