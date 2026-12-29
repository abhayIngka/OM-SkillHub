# 08. Detailed design (LLD)

- **Purpose:** Remove ambiguities that would cause two engineers to implement incompatible behavior.
- **Required inputs:** HLD and ADR revisions, early review evidence, journeys, NFRs and existing interfaces.
- **Prerequisites:** Before drafting or updating an LLD, verify a current [early independent review](11-architecture-validation.md) Pass for the HLD and significant ADRs. Read-only assessment may still report a missing gate.
- **Output:** [Low-level design](../assets/lld-template.md).

## Evidence to inspect

Run [discovery](discovery.md) against reviewed boundaries and decisions, existing component and interface definitions, transaction code, contracts, state models, tests, operating limits and recovery procedures. For a focused update compare the approved and working sequence and the triggering evidence first.

## Open questions to ask when unanswered

- Which component owns the operation, and what triggers it?
- Which guards, permissions, states and transaction boundaries apply?
- What happens under concurrency, timeout, duplicate delivery or partial commit?
- Which retries, deduplication rules, compensation or reconciliation are authorized?

## Actions

1. Decompose the chosen boundaries into modules. Specify responsibilities, inputs, outputs, errors, invariants and dependencies. Distinguish confirmed paths from proposed paths.
2. Describe state transitions, allowed actors and preconditions. Mark transaction start, commit and rollback, the source of truth and all effects beyond that transaction.
3. Document supported concurrency, ordering, duplicate, timeout and ambiguous-outcome rules. Cite idempotency scope, retry limits, backoff, compensation or reconciliation and terminal handling. Stop an unresolved branch rather than selecting a retry policy.
4. Trace what the caller sees, what persists and how the confirmed recovery avoids duplicate effects. For a failure-only edit leave unrelated paths intact.
5. Identify diagnostic events, correlation fields, redaction, metrics, alerts and operator actions. Map each invariant, quality budget and recovery path to an observable check. Reconcile names and states with the HLD and contracts.
6. Fill the Infrastructure, Data, Development, Operation and Security sections as tables, one row per IIARCH perspective question (HLD Template, IIARCH 942586222): geography, network, resources, environments, size, scaling and IaC; each entity's owner, operators, storage, retention, PII class, backup and audit proof; repository, isolation from production data, promotion, build, tests and feature flags; incident recovery, user requests, service and data-quality degradation, alerts, on-call, deployment and rollback; application and user access, static and dynamic protection, and a vault reference for each secret.

## Diagrams and schemas to create or update

Apply the [Mermaid lifecycle](mermaid-lifecycle.md) per view. Use **C4 Level 3 Component** for significant containers. Use **Level 4 Code** (`classDiagram`) only when class or interface detail is justified. For critical journeys link separate success and partial-failure sequence diagrams, workflow/activity branches and state-transition diagrams. Mark commits, guards and recovery outcomes.

## Validation

Reconcile each message with its operation, permissions, state change and durable effect. Check retry or compensation paths against the transaction boundary, contract, persistence and NFRs. Revalidate changed sources; identify any stale dependent view, test or handoff task.

**Decisions:** Fix the interface, consistency, concurrency and recovery guarantees. Leave interchangeable internal implementation choices to Engineering.

**Evidence:** Cite reviewed revisions, actual interfaces, relevant tests and [trace rows](definitions.md). Do not report proposed flows as observed.

## Exit criteria

Each applicable view has a recorded action and checks. Both flows reconcile with transaction and state rules. A reviewer can predict each durable effect, response and recovery check; unresolved behavior blocks that section.

**Template rules and completion check:** the LLD holds technology-specific detail for people working hands-on with the system and always refers to the HLD. Keep secrets in vaults and record only their reference. Success and partial-failure sequences agree with the component, activity and state views and the contracts, every partial effect has a recovery path and every invariant has a check.

**Blocked path:** With a missing or stale early Pass, stop design work and request that review. If detail changes a significant choice, return to [ADRs](07-architecture-decisions.md) and renew affected reviews.

**Next:** In a full workflow, [specify contracts](09-api-data-contracts.md).

For any page or child page use [Confluence publishing](confluence-publishing.md).
