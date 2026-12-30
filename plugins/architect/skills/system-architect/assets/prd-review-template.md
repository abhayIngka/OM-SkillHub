# PRD Review - {{product or capability}}

> *Instruction to be removed: PRD review against the Ingka PRD Template (SSPP 1467451840); rules and completion check in [01 PRD review](../references/01-prd-review.md).*

> *Instruction to be removed: Copy the [document control](_common/document-control.md) block; Reference holds the PRD ID, its template and exact revision. Add **Decision authority**: who resolves scope and acceptance disputes, or Unknown (Q-ID).*

## 1. Introduction

- **Purpose:** {{what this review must establish before design}}.
- **Scope:** {{included journeys}}. **Out of scope:** {{explicit exclusions and source, or Unknown (Q-ID)}}.
- **Goal and success measure:** {{target outcome, current baseline, KPI and validation method}}.

## 2. PRD Completeness

> *Instruction to be removed: Present is Yes, Partial or No; distinguish missing information from an explicit exclusion. Section titles are the SSPP PRD's. If the PRD uses the COS "05 PRD Template", map it by its headings (Problem Alignment, Solution Alignment, Launch Plan, Appendix) and record which template the PRD used in Reference.*

| # | PRD section | Present | Source section | Finding or Q-ID |
|---|---|---|---|---|
| 1 | Owners: Business Owner, Product Owner, Engineering Manager, Receiving Core Team | {{Yes, Partial or No}} | {{section}} | {{ID or none}} |
| 2 | Goal: target outcome, current baseline, definition of done | | | |
| 3 | Problem statement and target audience | | | |
| 4 | User and business value: benefit and link to strategy | | | |
| 5 | Proposed solution: approach and alternatives considered | | | |
| 6 | Out of scope | | | |
| 7 | Hypothesis and success metrics | | | |
| 8 | Acceptance criteria and operational readiness: service levels, operability, documentation, security, privacy, compliance | | | |
| 9 | Key Stakeholders, Dependencies and risks: including funding, operating cost and capacity | | | |
| 10 | Timeline and go-to market: launch date, go-to-market plan and delivery model | | | |
| 11 | Post-launch learnings and next steps: outcome, key learnings and handover confirmation | | | |

## 3. Use Cases

| UC ID | Actor | Trigger and precondition | Normal flow and outcome | Alternative and exception flows | Business rules | FR / NFR IDs | Acceptance check or gap |
|---|---|---|---|---|---|---|---|
| {{UC-01}} | {{role}} | {{starting state}} | {{visible result}} | {{what the actor sees on failure}} | {{rule and source}} | {{original IDs}} | {{Given / When / Then, or Q-ID}} |

## 4. Findings for the Product Owner

> *Instruction to be removed: One precise business choice per finding: an ambiguity, a contradiction (cite both sides) or a missing acceptance criterion.*

| Finding ID | Requirement and source | Issue | Design impact | Decision needed | Answer and source |
|---|---|---|---|---|---|
| {{F-01}} | {{ID and section}} | {{what cannot be inferred}} | {{boundary or check affected}} | {{business choice}} | {{evidence, or Unknown}} |

## 5. Traceability

> *Instruction to be removed: Affected rows only; the table is defined in [definitions](../references/definitions.md#evidence-and-identity). With no project trace table, start one in the project's architecture location. In review mode the rows are proposed.*

- **Affected trace rows:** {{requirement/NFR ID: added, changed or gap}}.
- **Project trace table:** {{location and revision}}.

## 6. Open Issues

> *Instruction to be removed: Copy the [Open Issues block](_common/open-issues.md) here in full.*

## 7. Contributors

> *Instruction to be removed: Copy the [Contributors block](_common/contributors.md) here in full.*

## 8. Revision History

> *Instruction to be removed: Copy the default variant of the [Revision History block](_common/revision-history.md) here in full.*
