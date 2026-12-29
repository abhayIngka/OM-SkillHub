# 12. Development handoff

- **Purpose:** Give Engineering an ordered, verifiable path through the reviewed design without starting implementation.
- **Required inputs:** Exact design package, traceability table, decision register, approved diagram catalogue, [review records](11-architecture-validation.md), explicit user approval of that reviewed revision, relevant project structure and verification conventions.
- **Prerequisites:** Confirm [Ready](definitions.md) before writing any implementation plan, including on direct requests and resumes. Match the approved revision to the current design, both independent reviews and all blocking rechecks.
- **Output:** [Implementation plan](../assets/implementation-plan-template.md) and [development handoff index](../assets/development-handoff-template.md).

## Evidence to inspect

Use [discovery](discovery.md) to compare approval and review records with current editable diagrams, renders, schema and contract revisions, operational decisions, dependency evidence, rollout gates and rollback limits. Verify unresolved items before producing the plan.

## Open questions to ask when unanswered

- Which exact design, catalogue, schema and contract revisions are approved?
- What are the implementation dependencies and migration order?
- Which rollout signals and rollback triggers govern the transition, and who owns operations?
- Which acceptance and recovery checks prove the outcome?

## Actions

1. Pin the approved design set and its constraints. Map modules and interfaces to verified paths where available. Label suggested locations `Proposed`; never invent an existing path or command.
2. Break work into small, independently verifiable tasks. Give each a stable ID, requirement and ADR links, dependencies, inputs and outputs, affected modules, expected behavior and a checkable result. Order prerequisites first and resolve cycles.
3. Specify each task's acceptance test, relevant contract checks, failure or boundary cases, verification steps and expected results. Describe the failing condition before the change and the observable success afterward. Do not run any steps.
4. Sequence compatible versions, data migration, reconciliation, rollout criteria, monitoring, rollback triggers and recovery. Identify operational readiness checks, remaining risks and confirmed responsibilities or gaps.
5. Check the plan against every trace row and interface. Ensure no task consumes an output before it exists. Index the plan, reviewed artifacts, approval, checks and residual risks by exact revision. Tell developers to read the accepted ADRs, in both Ingka formats, before changing the areas they cover, and link the ADR index or dashboard label. The handoff target is the Solution Architecture Design output: JIRA Epics/Stories/Tasks on Digital Product and Software System level, which the PO creates and prioritises; map each task to them without editing the backlog. Keep outputs local without separate publishing consent.

## Diagrams and schemas to create or update

Deliver links to the approved [diagram catalogue](mermaid-lifecycle.md), canonical editable Mermaid sources, available renders, schemas, dictionary, contracts, traceability and Open Questions and Decisions Register. Include applicable rollout, migration and rollback workflows. If an essential view must be created or changed, return it to the owning stage for verification, review and approval **before planning**.

## Validation

Resolve each handoff link to its approved revision. Check task order against producer/consumer compatibility and backfill prerequisites. Reconcile operational responsibilities, recovery paths, rollback triggers and acceptance tests with the diagrams and schema. Do not substitute a render for editable source.

**Decisions:** Determine the technical dependency order and verifiable task boundaries. Do not set backlog priority, estimates or release dates.

**Release dates:** Keep the Ingka Release Plan column names `Due date` (header table) and `Due Date` (phase tables). Write `Not set (owned by PO/Engineering)` unless the PO or Engineering supplied a date; then write that date and cite its source.

**Evidence:** Link approved revisions, independent review and rechecks, requirement IDs, ADRs, current project paths and test conventions. Expected results are not executed results.

## Exit criteria

Engineering can find the approved basis and verify each task, migration, rollback and operational control. The catalogue, register and deliverables match the approved package. No unresolved question blocks the work.

**Template rules and completion checks.** The plan records intended work, not executed results: every requirement has a task and a check, dependencies are acyclic, paths are confirmed or Proposed, and rollout and recovery have observable criteria. The handoff refers to artefacts by ID and revision rather than copying divergent versions, and implies no implementation, deployment, publication or [attachment upload](confluence-publishing.md#diagram-attachments): Engineering can find every approved artefact, editable diagram, schema and check, start with a dependency-safe task, and identify rollout limits, rollback and risks.

**Blocked path:** If approval is absent, vague or stale, a blocking question remains, or a required diagram, schema or review check is incomplete, withhold the plan. Name the precise gate and return to discovery, validation or approval. A missing publishing yes does not block local handoff.

**Next:** Deliver the requested local output and stop before implementation. Do not change code, execute tasks, deploy or update trackers.

For any page or child page use [Confluence publishing](confluence-publishing.md).
