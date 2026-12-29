# 01. PRD review

- **Purpose:** Identify what the design must support and which questions belong to the Product Owner.
- **Required inputs:** PRD or supplied requirements, source revision and scope of the review.
- **Prerequisites:** Identify the authoritative text. If versions disagree, cite both and ask which governs.
- **Output:** [PRD review](../assets/prd-review-template.md), separate from the PRD.

## Evidence to inspect

Use [discovery](discovery.md) on the PRD, acceptance criteria, approved scope decisions, existing journeys and business rules. Check the release and decision authority for each source.

## Open questions to ask when unanswered

- Which user journeys must the first release support, and what is explicitly out of scope?
- Who uses each journey, and what outcome must they observe?
- Which rules, decisions, exceptions and acceptance criteria govern that outcome?
- Who resolves disputed requirements?

## Actions

1. Extract the goal, success measures, actors, in-scope outcomes and exclusions. Link each to a section. Flag an absent boundary instead of deciding it.
2. Walk each critical journey from trigger to observable result. Include refusal, interruption and recovery where they affect acceptance.
3. Inventory FRs, NFRs, constraints and AC using the original IDs. Start the [traceability table](definitions.md). Connect each requirement to a journey and an observable check.
4. Compare journeys, rules and AC. Flag ambiguous terms, conflicting statements, missing failure criteria, unmeasurable targets and orphan requirements. Show the design consequence of each gap.
5. Return business choices to the Product Owner. Link unresolved items to register IDs; never rewrite the source.

## Diagrams and schemas to create or update

Record a [view action](mermaid-lifecycle.md) for the business workflow and preliminary system boundary. Show confirmed actors, decisions, normal outcomes and exception paths. Draw the boundary only where scope is confirmed. Identify unknown exits by Q-ID, not a speculative service.

## Validation

Walk the workflow against the source journeys. Check that every branch has a documented rule and expected result or a linked question. No option may appear as an accepted requirement.

**Decisions:** Which requirements can inform design now, and which depend on a business answer?

**Evidence:** Cite both sides of a contradiction, or the exact requirement missing an acceptance condition. Distinguish absent information from an explicit exclusion.

## Exit criteria

Every in-scope requirement is accounted for, each critical journey has a check or a gap, and the workflow and boundary have a recorded disposition. Return findings even if downstream design is blocked.

**Template completion check:** every requirement maps to a use case and an acceptance check or a named gap, and disputed business choices remain with the Product Owner.

**Blocked path:** If scope or the authoritative revision is unknown, request the governing decision. Hold dependent choices and return only supported findings.

**Next:** In a full workflow, [analyze current state](02-current-state-analysis.md). Otherwise return the review.

For any page or child page use [Confluence publishing](confluence-publishing.md).
