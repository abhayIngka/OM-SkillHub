# PRD Review - {{product or capability}}

> *Instruction to be removed: Review the supplied PRD against the Ingka PRD structure. Do not rewrite the PRD or decide business scope; return findings and questions to the Product Owner. Replace every placeholder with sourced content, `Not applicable` with evidence, or `Unknown (Q-ID)`. Completion check: every requirement maps to a use case and an acceptance check or a named gap, and disputed business choices remain with the Product Owner.*

| Field | Value |
|---|---|
| Status | {{Draft, Reviewed or Stale}} |
| Version | {{review revision}} |
| Owner | {{reviewing architect, or Unknown}} |
| Reference | {{PRD ID, Jira key and exact revision}} |
| Sources | {{PRD sections and supporting decisions with revisions}} |
| Decision authority | {{who resolves scope and acceptance disputes, or Unknown (Q-ID)}} |
| Assumptions | {{unverified PRD claims and Q-IDs; not design inputs}} |
| Last updated | {{YYYY-MM-DD}} |
| Next action | {{next unresolved source section or journey}} |

## 1. Introduction

- **Purpose:** {{what this review must establish before design}}.
- **Scope:** {{included journeys}}. **Out of scope:** {{explicit exclusions and source, or Unknown (Q-ID)}}.
- **Goal and success measure:** {{target outcome, current baseline, KPI and validation method}}.

## 2. PRD Completeness

> *Instruction to be removed: Check each Ingka PRD section. Use Yes, Partial or No. Distinguish missing information from an explicit exclusion.*

| # | PRD section | Present | Source section | Finding or Q-ID |
|---|---|---|---|---|
| 1 | Owners: Business Owner, Product Owner, Engineering Manager, receiving team | {{Yes, Partial or No}} | {{section}} | {{ID or none}} |
| 2 | Goal: target outcome, current baseline, definition of done | {{Yes, Partial or No}} | {{section}} | {{ID or none}} |
| 3 | Problem statement and target audience | {{Yes, Partial or No}} | {{section}} | {{ID or none}} |
| 4 | User and business value, link to strategy | {{Yes, Partial or No}} | {{section}} | {{ID or none}} |
| 5 | Proposed solution and alternatives considered | {{Yes, Partial or No}} | {{section}} | {{ID or none}} |
| 6 | Out of scope | {{Yes, Partial or No}} | {{section}} | {{ID or none}} |
| 7 | Hypothesis and success metrics | {{Yes, Partial or No}} | {{section}} | {{ID or none}} |
| 8 | Acceptance criteria and operational readiness: service levels, operability, documentation, security, privacy, compliance | {{Yes, Partial or No}} | {{section}} | {{ID or none}} |
| 9 | Key stakeholders, dependencies and risks, including funding, cost and capacity | {{Yes, Partial or No}} | {{section}} | {{ID or none}} |
| 10 | Timeline, go-to-market and delivery model | {{Yes, Partial or No}} | {{section}} | {{ID or none}} |
| 11 | Post-launch learnings and handover confirmation | {{Yes, Partial or No}} | {{section}} | {{ID or none}} |

## 3. Use Cases

| UC ID | Actor | Trigger and precondition | Normal flow and outcome | Alternative and exception flows | Business rules | FR / NFR IDs | Acceptance check or gap |
|---|---|---|---|---|---|---|---|
| {{UC-01}} | {{role}} | {{starting state}} | {{visible result}} | {{what the actor sees on failure or interruption}} | {{rule and source}} | {{original IDs}} | {{Given / When / Then, or Q-ID}} |

## 4. Findings for the Product Owner

> *Instruction to be removed: Issue is an ambiguity, a contradiction (cite both sides) or a missing acceptance criterion. Ask for one precise business choice per finding.*

| Finding ID | Requirement and source | Issue | Design impact | Decision needed | Answer and source |
|---|---|---|---|---|---|
| {{F-01}} | {{ID and section}} | {{what cannot be inferred}} | {{boundary or check affected}} | {{business choice}} | {{decision evidence or Unknown}} |

## 5. Traceability

> *Instruction to be removed: Start the project trace table here if none exists. In review mode return proposed rows separately.*

| Requirement/NFR | Question or decision | ADR | Diagram ID and revision | Component | API/event | Entity or schema | Verification | Gap |
|---|---|---|---|---|---|---|---|---|
| {{ID and behaviour}} | {{Q-ID or decision}} | {{ADR ID or none}} | {{workflow view and revision}} | {{confirmed boundary}} | {{exchange}} | {{model ID}} | {{acceptance check and evidence}} | {{blocked work and Q-ID}} |

## 6. Open Issues

> *Instruction to be removed: List only Q-IDs from the project register that affect this document. Do not create a second register.*

| Topic ID | Subject | Description and impact | Blocks | Resp | Status | Prio |
|---|---|---|---|---|---|---|
| {{Q-ID}} | {{short title}} | {{what is unknown and what it changes}} | {{section, check or gate}} | {{responsible for resolution, or Unknown}} | {{Open, Deferred or Answered}} | {{High, Medium or Low}} |

## 7. Contributors

| Role | Name, role and organisation |
|---|---|
| Responsible | {{accountable architect, or Unknown}} |
| Contributors | {{Product Owner and specialists consulted}} |

## 8. Revision History

| Date | Version | Description | Review and approval | Updated by |
|---|---|---|---|---|
| {{YYYY-MM-DD}} | {{revision}} | {{significant change and reason}} | {{reviewer, outcome and disposition, or pending}} | {{name or agent}} |
