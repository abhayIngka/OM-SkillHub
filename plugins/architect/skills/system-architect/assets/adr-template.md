# {{stable ADR ID}} - {{one decision in active language}}

- **Version:** {{record revision}}. **Status:** Proposed.
- **Sources:** {{requirement IDs, design revision, constraints and evidence links}}.
- **Decision authority:** {{confirmed authority and explicit decision evidence, otherwise Unknown}}.
- **Relationships:** {{prior ADR and conflict; proposed successor or accepted supersession link, if applicable}}.
- **Question and decision links:** {{register IDs, answer sources and reopened questions}}.

## Context

{{State the decision question, why it matters now, what changed, and which constraints cannot be traded away.}}

| Option | Fit and evidence | Benefits | Costs or failure modes | Disposition and reason |
|---|---|---|---|---|
| {{current choice or no change}} | {{constraint IDs}} | {{what it preserves}} | {{remaining gap}} | {{retain or rule out}} |
| {{alternative}} | {{supporting evidence}} | {{improvement}} | {{migration and operating burden}} | {{recommend or reject}} |

## Decision and consequences

- **Choice:** {{specific rule or boundary; identify the user's approach choice separately from ADR acceptance}}.
- **Rationale:** {{decisive constraint, strongest alternative and why it loses}}.
- **Consequences:** {{benefits, disadvantages, affected components, contracts and trace rows}}.
- **Mitigation and verification:** {{how to limit downside and demonstrate the invariant}}.
- **Revisit trigger:** {{measurable condition or changed requirement, evidence source and next action}}.

Example only: `ADR-004 (Proposed) would supersede ADR-002 if accepted. The new requirement for atomic reservation conflicts with the earlier split write. Revisit if both records can no longer share a transaction.`

## Diagram and schema impact

Link the actual elements and revisions. For significant changes keep the baseline and candidate separate. Exclude rejected options from approved views.

| Before view and element | After view and element | Change in meaning | Schema / contract versions | Checks and approval to renew |
|---|---|---|---|---|
| {{ID, revision, node or edge}} | {{distinct view ID, revision and designation}} | {{ownership, relationship or behavior change}} | {{before and after links}} | {{affected gate and recheck}} |

## Decision history

| Revision | Review history and disposition | Status change | Authority and evidence | Downstream impact |
|---|---|---|---|---|
| {{revision}} | {{reviewer and result or pending}} | {{old to new, if any}} | {{explicit decision source}} | {{designs, tests and reviews to refresh}} |

- **Source assumptions:** {{unproven premises and question IDs, not rationale}}.
- **Unresolved questions:** {{remaining choice, affected element, consequence and evidence needed}}.
- **Resume:** {{next review or decision}}.

**Complete when:** One decision has a stable ID, alternatives, linked revisions, consequences and a trigger. Status is evidenced; any accepted predecessor remains intact and governs until its successor is accepted.
