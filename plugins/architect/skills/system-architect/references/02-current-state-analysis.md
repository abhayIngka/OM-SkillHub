# 02. Current-state analysis

- **Purpose:** Establish the real starting point and the smallest change boundary.
- **Required inputs:** A critical journey or requirement, available repository or system documentation, and known external systems.
- **Prerequisites:** Identify the system and revision in scope from the [PRD review](01-prd-review.md) or equivalent. Check access before claiming coverage.
- **Output:** [Current-state map](../assets/current-state-template.md).

## Evidence to inspect

Use [discovery](discovery.md) on the relevant repository revision, entry points, tests, service inventory, approved ADRs, diagram sources, integration contracts, database migrations, schema snapshots and deployment configuration. Compare like environments and versions.

## Open questions to ask when unanswered

- Is this greenfield work, an extension, a replacement or a migration?
- Which systems and data stores exist? Who owns each, and which repositories and environments represent them?
- Which integrations, data formats and behaviors must remain compatible?

## Actions

1. Select a representative journey and its failure case. Locate the actual trigger: a route, user action, job or message. Record what was inspected.
2. Follow it through validation and authorization, services, reads and writes, transaction boundaries, integrations and the response. Identify the source of truth, callers, data owners and deployment dependencies where known.
3. Find tests for that path. Connect assertions to behavior, including timeout or partial failure. Distinguish reading a test from seeing it pass.
4. Compare observed behavior with documentation, accepted ADRs and required outcomes, and IaC with the live environment. Mark conflicting evidence and gaps in the [trace](definitions.md); record tech debt and concerns with `[TODO]` or `[ASK USER]` markers that each get a register Q-ID, and list every evidence source inspected. If a new requirement conflicts with an accepted ADR, flag the affected path and propose [a successor](07-architecture-decisions.md), not an edit to history.
5. For confirmed greenfield work, state what does not exist. Map only evidenced external producers, consumers, identity, data and hosting constraints. Register unconfirmed dependencies.

## Diagrams and schemas to create or update

Choose a [catalogue action](mermaid-lifecycle.md) per **as-is** view: C4 Level 1 context, Level 2 containers, current deployment, integration flows, critical sequence and logical ER view. Link the corresponding existing schema and migration baseline. Never invent an as-is system for greenfield work; cite confirmed absence for exclusions.

## Validation

Reconcile the sequence against actual calls and tests, the deployment against configuration and the ER relationships against keys, uniqueness and nullability. If schema and ER disagree, cite the exact revisions and ask which relationship governs before changing either.

**Decisions:** Identify what can be reused, what must change and which dependencies require confirmation.

**Evidence:** Cite paths and symbols, test names, configuration keys without values, document sections and revisions. Label unobserved hops.

## Exit criteria

Each hop, dependency, test and view has a source or explicit gap. The as-is baseline stays distinct from approved future changes. Greenfield analysis identifies only confirmed integration context.

**Template rules and completion check:** describe only what is observed today and never draw a proposed element as current. For a solution scope across several systems, add the Solution Dependency Overview's System Landscape view and Software Capabilities table. A reader can retrace the journey, compare each view with its evidence and tell confirmed greenfield absences from inaccessible sources.

**Blocked path:** Missing access is not proof of greenfield status. Name the unreadable boundary, request the smallest missing source and stop claims about that hop.

**Next:** In a full workflow, [define quality targets](03-nfr-definition.md).

For any page or child page use [Confluence publishing](confluence-publishing.md).
