# Architecture review - {{scope and design revision}}

- **Version:** {{review record revision}}. **Status:** {{document status}}.
- **Scope:** {{early, integrated or focused; precise boundaries and exclusions}}.
- **Sources:** {{PRD and AC, constraints, trace table, register, catalogue, prior findings and exact revisions}}.
- **Review basis:** {{independent senior architect and independence evidence, or Self-review - independent review pending}}.
- **Question for reviewer:** {{what this gate must establish, without suggesting a verdict}}.

## Review packet

| Artifact | Exact revision and section | Applicable requirement / constraint | Changes since prior review |
|---|---|---|---|
| {{HLD, ADR, view, schema or other input}} | {{link and immutable revision or version}} | {{ID and acceptance condition}} | {{trigger, scope and impact list}} |

## Pass 1 - requirements coverage

Link the project trace. Record the reviewed rows or proposed corrections separately; do not edit the source during review.

| Requirement/NFR | Question or decision | ADR | Diagram ID and revision | Component | API/event | Entity or schema | Verification | Gap |
|---|---|---|---|---|---|---|---|---|
| {{source ID and AC}} | {{Q-ID or sourced choice}} | {{record and revision}} | {{link and element}} | {{responsible boundary}} | {{versioned exchange}} | {{dictionary and schema version}} | {{test, expected outcome and evidence}} | {{conflict or omission}} |

**Coverage result:** {{unmapped requirements, unsupported scope and gaps, or evidence of coverage}}.

## Pass 2 - design quality

| Check | Artifacts compared | Outcome and evidence | Finding ID |
|---|---|---|---|
| {{quality question}} | {{sections and revisions}} | {{consistent, conflicting or unknown, with basis}} | {{ID or none}} |

Reconcile diagrams, decisions, LLD, contracts, deployment and controls. Challenge complexity, coupling, ownership, NFR feasibility, security, failure recovery and migration safety.

| Independent walkthrough | View IDs, revisions and steps | Contract, entity and state | Expected result vs evidence | Finding / recheck |
|---|---|---|---|---|
| Normal journey | {{actor through durable effect}} | {{authorized operation, write and result}} | {{AC and NFR evidence}} | {{ID or supported conclusion}} |
| Failure / retry | {{fault point through recovery}} | {{partial effects, duplication rule and terminal state}} | {{recovery evidence or gap}} | {{ID or supported conclusion}} |

| Diagram ID and revision | Syntax evidence | Rendering evidence | Visual readability | Architectural meaning |
|---|---|---|---|---|
| {{exact catalogue entry}} | {{MCP check or pending}} | {{same-source result or pending}} | {{inspection or unchecked}} | {{semantic comparison against requirements, decisions, schema and contracts}} |

## Findings and resolution

| severity | artifact and section | evidence | impact | correction | recheck |
|---|---|---|---|---|---|
| {{Critical, Major or Minor}} | {{finding ID, artifact, diagram ID and revision, element or schema locator}} | {{conflicting facts or gap}} | {{failed outcome}} | {{specific action and resolution evidence}} | {{independent reviewer, corrected revision and result or pending}} |

Example only: `Major - F-2: the LLD permits a retried write but the contract promises a single result. Define atomic replay behavior and recheck both documents against the lost-reply case.`

## Separate outcomes

- **Review verdict:** {{Pending, Changes required or Pass, with evidence for both passes}}.
- **User design approval:** {{explicit response, exact reviewed revision and source, or pending}}.
- **Design readiness:** {{Ready, Conditional or Blocked; reason and next gate}}.
- **Publishing permission:** {{not requested or separate page-specific record; never inferred}}.
- **Source assumptions:** {{unverified claims and review limitations}}.
- **Unresolved questions:** {{register IDs, blocking findings, stale evidence, required proof and approvals}}.
- **Review history:** {{review rounds, revisions, corrections, independent rechecks and dispositions}}.
- **Resume:** {{next correction, review or user decision}}.

**Complete when:** Both checks and walkthroughs, independence, findings and verdict are reproducible. Missing required verification, unresolved blocking questions, stale approvals and unresolved Critical or Major findings remain visible blockers.
