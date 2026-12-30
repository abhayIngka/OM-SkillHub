# ADR-{{DDD}}-{{XXXXX}}-{{NNN}} {{ADR Title}}

> *Instruction to be removed: Solution ADR in the Ingka Solution ADR Template format (EARCH 1280407851), for a decision owned by a solution design context, project or team. Choose the format, ID and content with [07 Architecture decisions](../references/07-architecture-decisions.md); Status follows the [two-layer status model](../references/definitions.md#adr-status). Keep the Summary row names and `*` markers exactly: the ADR Dashboard reports them. Publish the Summary table inside a Page Properties macro with no header row, as described in [Ingka page conventions](../references/confluence-publishing.md#ingka-page-conventions).*

## Summary

This table provides a summary of topic and decision progress.

| Field | Value | Explanation |
|---|---|---|
| ID* | ADR-{{DDD}}-{{XXXXX}}-{{NNN}} | An unique ADR identifier where:<br>DDD is the standard Digital Domain abbreviation, e.g. OMP<br>XXXXX represent unique Solution Design context or architecture forum on Level 3. |
| ADR Title* | {{what will be done}} | A concise statement that clearly describes the ADR topic. |
| Subject Area | {{category}} | Optional. Category for architecture topic to which the ADR belongs such as *System Capability, Integration, Data Model, Technology Platform, Security etc.* |
| Valid From* | {{YYYY-MM-DD}} | When decision is valid. Format YYYY-MM-DD. |
| Revising Moment | {{YYYY-MM-DD}} | When decision should be revisited. Format YYYY-MM-DD. |
| Status* | {{Ingka Status value; Early-stage for a new ADR}} | *Characteristics — Status*<br>New and work is yet to start. — Early-stage<br>Not yet ready for decision. — In progress<br>Ready for decision — Decision ready<br>Waiting for decision-making body — Decision pending<br>Approved given specific condition — Conditionally Approved<br>Approved — Approved<br>Rejected — REJECTED |
| Decision Summary* | {{about 60 words once Approved or REJECTED; otherwise Pending decision}} | Decision statement and short motivation filled out once it has been approved or rejected. |
| Jira Reference | {{Jira key, or None}} | Reference to Jira Issues that represents ADR work |
| Impact Rating* | {{Red, Amber or Green, with reason}} | [Red] / [Yellow] / [Green] Indicating impact on RCMP Way Forward implementation effort, business acceptance and timeline. |
| Driver* | {{person, or Unknown (Q-ID)}} | The person responsible for concluding ADR. |
| Approval Body* | {{organisational unit, project or team, or Unknown (Q-ID)}} | Reference to organisational unit, project or development team that is responsible for making the architecture decision |
| Contributor | {{names and roles}} | People actively involved in ADR work and documentation. |
| Informed | {{names or groups}} | People that should be informed once decision taken. |

## Problem Description

{{The situation or problem that requires a decision: background, constraints and references with revisions; about 80 words.}}

## Decision Proposal

{{The proposed or made decision, with its rationale (at most 6 bullets) and assumptions.}}

## Decision Options

{{Option 0 - Keep the current design first, then each evaluated option with why it was or was not chosen; at most 4 options.}}

## Implications

{{Expected positive and negative outcomes; affected components, contracts, trace rows and diagram and schema impact by view ID and revision. Limitation: what becomes harder, with mitigation and verification.}}

## Decision Execution & Compliance

{{For a decision with major implications: communication or change plan, processes or technical mechanisms that implement it, and how compliance is followed up.}}

## Open Issues

| Topic | Description | Reference | Responsible |
|---|---|---|---|
| {{Q-ID}} | {{what is unknown and what it blocks}} | {{register revision or Jira key}} | {{name, or Unknown}} |

## Risks

{{What could go wrong, and how it will be mitigated.}}

## Journal

| Date | Description | Updated by |
|---|---|---|
| {{YYYY-MM-DD}} | {{Initiated document; then approach choice, decision authority evidence, version, status change or review outcome}} | {{name or agent}} |
