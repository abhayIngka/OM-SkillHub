# 06. Solution architecture (HLD)

- **Purpose:** Show how the chosen approach satisfies the requirements across system boundaries.
- **Required inputs:** Journeys, current or greenfield context, NFRs, constraints, decision history and the chosen approach.
- **Prerequisites:** Confirm the significant [approach choice](05-technology-evaluation.md) or obtain it from the user. Resolve conflicting accepted decisions before treating a replacement as binding.
- **Output:** [High-level design](../assets/hld-template.md).

## Evidence to inspect

Apply [discovery](discovery.md) to the business boundary, approved options, ownership records, data classifications, interface contracts, NFRs, network and hosting standards, existing diagrams and environment configurations.

## Open questions to ask when unanswered

- Where does the system boundary lie? Who owns each capability and its data?
- Which exchanges are synchronous or asynchronous, and what data crosses each boundary?
- Which environments, hosting regions, network zones, scaling and failover arrangements are approved?

## Actions

1. State intent, exclusions and constraints. Explain the design in a short narrative from an actor's request to a durable outcome. Distinguish existing from proposed components.
2. Identify actors, external systems, trust and failure boundaries. Trace interactions by direction, data, known protocol and confirmed delivery mode. Do not infer delivery guarantees from arrows.
3. For each component, show responsibility, owner if known, authoritative data, permitted writers and interfaces. Explain why a separate component is needed. Reuse a simpler boundary if it works.
4. Map logical containers to evidenced deployment units. Describe confirmed redundancy, capacity, dependency loss, degraded behavior, restoration, monitoring, alerting, migration, rollout and rollback. Explain local development and diagnosis. Register missing arrangements.
5. Trace each significant choice to an NFR or FR, the mechanism and its verification. Reconcile diagram labels with the text. Review the draft with the user, revise it, and identify significant choices for ADRs.

## Diagrams and schemas to create or update

Record a [catalogue action](mermaid-lifecycle.md) for each to-be view:

- **C4 Level 1 System Context:** actors, system scope and external relationships.
- **C4 Level 2 Container:** logical applications, stores, interfaces and owners.
- **Deployment topology:** actual or approved environments, zones, runtime nodes, instances and failure domains, distinct from logical containers.
- **Integration, data-flow and trust boundaries:** direction, payload, interaction mode, controls and critical dependencies. Link confirmed migration and recovery flows.

## Validation

Trace a critical outcome across all levels. Check that each deployment unit maps to a logical responsibility, each exchange has consistent endpoints, and no option, rejected choice or invented infrastructure appears as approved.

**Decisions:** Which boundaries, ownership rules and failure behaviors are essential? What alternatives were rejected and why?

**Evidence:** Link requirements, constraint sources, calculations, observations and [trace rows](definitions.md). Mark untested resilience claims as proposed.

## Exit criteria

The required views and their check records agree, quality claims have tests, and significant choices are identified for review. Blocked boundaries remain visible in the register and cannot be finalized.

**Blocked path:** Hold disputed boundaries for evidence or a user choice. Never proceed to detailed design on an unreviewed HLD.

**Next:** Record [significant ADRs](07-architecture-decisions.md). Request [early independent senior review](11-architecture-validation.md) of the HLD and those ADRs before 08, even if there are no new ADRs.

For any page or child page use [Confluence publishing](confluence-publishing.md).
