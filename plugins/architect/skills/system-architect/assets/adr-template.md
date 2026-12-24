# {{ADR ID}} {{ADR title}}

> *Instruction to be removed: Follow the Ingka ADR Template v1.2. Use one ADR per significant decision. Keep an existing ID. For a new ID use the assigned forum scope (ADR-EA-{{forum}}-NNN) or solution scope (ADR-{{domain}}-{{scope}}-NNN); never invent an allocation. Write the title as the decision in active language. Status mapping: Early-stage, In progress, Decision ready, Decision pending and Conditionally Approved mean Proposed; Approved means Accepted and requires a cited decision by the approval body; REJECTED means Rejected. Never overwrite an accepted ADR: propose a successor and record Superseded Decisions. Completion check: one decision with alternatives, linked revisions, consequences and a revising moment, with status evidenced.*

## Overview

| Field name | ADR-specific content |
|---|---|
| Status | {{Early-stage, In progress, Decision ready, Decision pending, Conditionally Approved, Approved or REJECTED}} |
| Decision summary | {{decision and short motivation once approved or rejected; otherwise pending}} |
| Jira reference | {{key, or none}} |
| Impact rating | {{high, medium or low, with reason}} |
| Digital domain | {{domain, or Unknown}} |
| Driver | {{person responsible for concluding the ADR, or Unknown}} |
| Approval body | {{exact forum, council or team name, or Unknown (Q-ID)}} |
| Contributor | {{people with subject knowledge}} |
| Informed | {{people affected by the decision}} |

## Decision Execution and Compliance

| Field name | ADR-specific content |
|---|---|
| Decision compliance status | {{Red, Amber or Green with evidence, or Unknown}} |
| Last updated | {{YYYY-MM-DD}} |
| Decision execution mechanism | {{communication, process or technical mechanism that implements the decision}} |
| Decision enforcement expectation | {{how strictly it must be followed and how compliance is followed up}} |

## Content

| Field name | ADR-specific content |
|---|---|
| ID | {{ADR ID}} |
| ADR title | {{what will be done, not what is prohibited}} |
| Subject area | {{architecture, integration, data model, technology platform, security or other}} |
| Sources | {{requirement IDs, design revision, constraints and evidence}} |
| Valid from | {{YYYY-MM-DD}} |
| Revising moment | {{date or measurable trigger and evidence source}} |

### Problem Description

{{The key question this decision answers, why it matters now and what changed.}}

### Motivation

{{Why the decision is needed: background and context.}}

### Assumptions and Constraints

- **Assumptions:** {{unproven premises and Q-IDs; not rationale}}.
- **Constraints:** {{constraints that cannot be traded away}}.

### Decision Options

> *Instruction to be removed: Include the current choice or no change. Repeat one row per option.*

| Option | Pros | Cons | Implications | Disposition and reason |
|---|---|---|---|---|
| {{Option A: name}} | {{benefits and supporting evidence}} | {{costs or failure modes}} | {{migration and operating burden}} | {{Proposed, Rejected or Retained, and why}} |

### Proposed or Selected Decision

- **Decision:** {{option and specific rule or boundary}}.
- **Rationale:** {{decisive constraint, strongest alternative and why it loses}}.
- **User approach choice:** {{the user's choice and source, kept separate from ADR acceptance}}.
- **Decision authority evidence:** {{explicit decision by the approval body, or pending}}.

### Implications

- **Decision implication:** {{benefits, disadvantages, affected components, contracts and trace rows}}.
- **Limitation:** {{what the decision prevents or constrains}}.
- **Mitigation and verification:** {{how to limit downside and demonstrate the invariant}}.

### Impacted Digital Domains, Products and Requirements

- **Impacted domains or products:** {{list}}.
- **Derived requirements:** {{new obligations created by this decision}}.
- **Related decisions:** {{ADR IDs and relationship}}.
- **Superseded decisions:** {{ADR ID this replaces, only after acceptance; otherwise none}}.

### Risks

| Risk | Impact | Mitigation | Owner |
|---|---|---|---|
| {{what could go wrong}} | {{effect}} | {{action}} | {{role, or Unknown}} |

### Addendum - Diagram and Schema Impact

> *Instruction to be removed: Keep baseline and candidate views separate for significant changes. Exclude rejected options from approved views.*

| Before view and element | After view and element | Change in meaning | Schema / contract versions | Checks and approval to renew |
|---|---|---|---|---|
| {{diagram ID, revision, node or edge}} | {{distinct view ID, revision and designation}} | {{ownership, relationship or behaviour change}} | {{before and after}} | {{affected gate and recheck}} |

## Open Issues

> *Instruction to be removed: List only Q-IDs from the project register that affect this decision. Do not create a second register.*

| Topic ID | Subject | Description and impact | Blocks | Resp | Status | Prio |
|---|---|---|---|---|---|---|
| {{Q-ID}} | {{short title}} | {{what is unknown and what it changes}} | {{section, check or gate}} | {{responsible for resolution, or Unknown}} | {{Open, Deferred or Answered}} | {{High, Medium or Low}} |

## Journal

| Date | Version | Event | Review and status change | Updated by |
|---|---|---|---|---|
| {{YYYY-MM-DD}} | {{revision}} | {{what happened}} | {{reviewer and outcome; old to new status and decision source; downstream designs, tests and reviews to refresh}} | {{name or agent}} |
