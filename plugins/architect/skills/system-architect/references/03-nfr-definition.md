# 03. NFR definition

- **Purpose:** Define measurable quality scenarios without inventing workloads or targets.
- **Required inputs:** Journeys, known constraints, expected operating conditions and any measurements or agreements.
- **Prerequisites:** Identify the affected boundary from [current state](02-current-state-analysis.md) or confirmed greenfield context. A missing measurement is not an agreed limit.
- **Output:** [NFR catalogue](../assets/nfr-catalogue-template.md).

## Evidence to inspect

Use [discovery](discovery.md) on agreements, workload reports, measurement windows, operating budgets, accessibility and retention standards, recovery objectives, current flows and data ownership.

## Open questions to ask when unanswered

- What are normal and peak volumes, growth expectations and payload sizes?
- Which latency percentiles, availability windows, recovery time (RTO) and data loss (RPO) limits apply?
- What consistency, retention, accessibility, observability and cost limits are binding?
- How is each metric measured, over which population and window, and who confirms the limit?

## Actions

1. Screen performance, availability, recovery, scalability, privacy, accessibility, observability and cost. Add domain-specific attributes. Explain exclusions.
2. Per relevant attribute, describe the stimulus, environment and expected response. Record supported values for metric, target and comparator, unit, load or population, measurement window and verification method with pass/fail conditions.
3. Separate measured baselines, agreed limits and any explicitly sourced proposals. Mark missing values `Unknown` with Q-IDs. Ask for missing targets; do not supply example numbers, inferred limits or defaults.
4. Define measurement boundaries. For example, specify which requests count in a latency percentile, the downtime denominator, or how recovery time and data loss will be assessed.
5. Check for incompatible targets, such as cost versus redundancy. Link the [requirement and evidence](definitions.md) to the affected component and planned verification. Ask about the limit that changes the design first.

## Diagrams and schemas to create or update

Use the [view catalogue](mermaid-lifecycle.md) to map confirmed NFR IDs to critical paths, affected components, data stores and recovery flows. Annotate or link existing views. A recovery objective does not establish a replica, region or failover mechanism.

## Validation

Check units, denominators, percentiles, scope and measurement windows against the evidence. Trace each limit to the affected path and test. Do not derive a target from a baseline.

**Decisions:** Which limits are binding, which are candidate budgets and which need measurement before choosing a design?

**Evidence:** Cite the agreement, measurement setup and sample window separately. Flag estimates and non-comparable environments.

## Exit criteria

Every applicable NFR maps to an evidenced scenario and verification method or a named blocker. Critical and recovery paths have recorded actions. Only confirmed limits can constrain design.

**Template rules and completion check:** give latency percentiles, availability windows, RTO and RPO their own IDs. Keep observed, agreed and proposed values distinct; BYT desired default values are team defaults, not agreed targets. Every applicable BYT area maps to a flow and a measurement definition or a named gap, and a missing target still blocks dependent decisions.

**Blocked path:** If load, measurement scope or a hard target is missing, stop dependent sizing, trade-offs and verification thresholds. Return the highest-impact question first.

**Next:** In a full workflow, [assess feasibility](04-technical-feasibility.md).

For any page or child page use [Confluence publishing](confluence-publishing.md).
