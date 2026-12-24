# Development Handoff - {{system and approved design revision}}

> *Instruction to be removed: Index the approved design set for the receiving engineering team. Ingka has no dedicated handoff template; this follows the Ingka references-table, operations and revision-history conventions. Refer to existing artefacts by ID and revision rather than copying divergent versions. No implementation, deployment, publication or attachment upload is implied. Completion check: Engineering can find every approved artefact, editable diagram, schema and check, start with a dependency-safe task, and identify rollout limits, rollback and risks.*

| Field | Value |
|---|---|
| Status | {{Draft, Reviewed or Stale}} |
| Version | {{handoff revision}} |
| Owner | {{responsible architect, or Unknown}} |
| Receiving team | {{engineering team and contact role, or Unknown}} |
| Reference | {{Jira epic or source ID}} |
| Readiness basis | {{independent early and integrated reviews, blocking rechecks, cleared register and explicit user approval of the same revision}} |
| Assumptions | {{unverified non-blocking claims excluded from scope}} |
| Last updated | {{YYYY-MM-DD}} |
| Next action | {{next documentation action, or handoff complete}} |

## 1. Introduction

- **Purpose:** {{what the receiving team needs to start}}.
- **Scope:** {{intended behaviour, exclusions and technical constraints}}.
- **Start with:** {{first plan task ID, its entry conditions and why it comes first}}.

## 2. Approved Design Set

| # | Item | Description | Reference and revision | Remark |
|---|---|---|---|---|
| 1 | Implementation and Release Plan | {{task order and first outcome}} | {{ID and revision}} | {{entry conditions}} |
| 2 | Solution High Level Design | {{boundaries and responsibilities}} | {{ID and revision}} | {{note}} |
| 3 | Architecture Decision Records | {{decisions governing implementation}} | {{IDs and revisions}} | {{status}} |
| 4 | Low Level Design | {{interfaces, states and recovery}} | {{ID and revision}} | {{note}} |
| 5 | Non-Functional Requirements | {{agreed limits}} | {{ID and revision}} | {{note}} |
| 6 | API and Data Contracts | {{exchanges}} | {{IDs and versions}} | {{note}} |
| 7 | Data Model and Data Dictionary | {{logical, physical and field definitions}} | {{IDs and revisions}} | {{note}} |
| 8 | Security and Compliance Assessment | {{controls and remediation}} | {{ID and revision}} | {{note}} |
| 9 | Architecture Review | {{verdict and residual risks}} | {{ID and revision}} | {{note}} |
| 10 | Open Issues and Decisions Register | {{current dispositions}} | {{revision}} | {{note}} |
| 11 | Diagram Catalogue and traceability | {{approved views and trace table}} | {{revisions}} | {{note}} |

## 3. Diagrams

| Catalogue entry and approved revision | Editable source location | Available render and format | Verification evidence | Dependent tasks |
|---|---|---|---|---|
| {{ID, title and revision}} | {{canonical .mmd file or document block}} | {{permitted reference at the same revision, or unavailable}} | {{syntax, render, readability and meaning checks}} | {{task IDs and related schema or contract}} |

## 4. Acceptance and Dependencies

| FR / NFR and trace row | ADR / module | Prerequisite task or external dependency | Contract check | Acceptance test and expected result | Evidence still needed |
|---|---|---|---|---|---|
| {{ID and acceptance criterion}} | {{decision and boundary}} | {{dependency and readiness signal}} | {{versions, producer and consumer}} | {{Given / When / Then, including failure}} | {{planned proof; not an assumed pass}} |

## 5. Transition and Operations

| Phase | Prerequisite and plan task | Success signal and window | Failure trigger | Recovery / rollback and verification |
|---|---|---|---|---|
| {{migration, rollout or operational readiness}} | {{coexistence, data checks and sequence}} | {{measure and threshold}} | {{stop condition}} | {{restore or reconcile, then prove consistency}} |

- **Operations:** {{monitoring, alerts, runbooks, support contacts if confirmed and responsibility gaps}}.
- **Remaining risks:** {{exposure, mitigation, escalation trigger and decision evidence}}.

## 6. Open Issues

> *Instruction to be removed: Non-blocking Q-IDs only. Flag any change that invalidates the handoff.*

| Topic ID | Subject | Description and impact | Blocks | Resp | Status | Prio |
|---|---|---|---|---|---|---|
| {{Q-ID}} | {{short title}} | {{what is unknown and what it changes}} | {{section, check or gate}} | {{responsible for resolution, or Unknown}} | {{Open, Deferred or Answered}} | {{High, Medium or Low}} |

## 7. Contributors

| Role | Name, role and organisation |
|---|---|
| Responsible for Solution Design | {{name, or Unknown}} |
| Receiving engineering team | {{team and roles}} |

## 8. Revision History

| Date | Version | Description | Review and approval | Updated by |
|---|---|---|---|---|
| {{YYYY-MM-DD}} | {{revision}} | {{significant change and reason}} | {{reviewer, findings and disposition, or pending}} | {{name or agent}} |
