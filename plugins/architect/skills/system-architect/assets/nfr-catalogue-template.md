# Non-Functional Requirements - {{system or service}}

> *Instruction to be removed: Ingka NFR category template (FMST 765533344) with the BYT NFR areas (BYT 663383696); rules and completion check in [03 NFR definition](../references/03-nfr-definition.md).*

> *Instruction to be removed: Copy the [document control](_common/document-control.md) block. Add **Reviewers**: Product Owner and team, or pending.*

## 1. Introduction

- **Scope:** {{services and journeys covered}}.
- **Operating envelope:** {{normal and peak volume, growth and payload sizes with sources, or Q-IDs}}.
- **Applying the catalogue:** {{new work: all relevant requirements apply; existing components: non-compliance becomes tracked technical debt; reviewed with the Product Owner}}.

## 2. Business Flows and Systems

- {{business flows and the systems considered, with sources}}.

## 3. Requirements

### 3.1 Stakeholder Scenarios

| Stakeholders | Scenario of use of the KPI |
|---|---|
| {{role}} | {{stimulus, environment and expected response}} |

### 3.2 Requirements Table

> *Instruction to be removed: One ID per independently verifiable outcome, at least one row per BYT NFR area (1-13). Tag holds the BYT area; Default target holds only an agreed value with its authority, or Unknown (Q-ID); Comment states applicability.*

| ID | Title | Description | Scope | KPI | Default target | Recommended tools | Recommended MoSCoW | Source | Tag | Comment |
|---|---|---|---|---|---|---|---|---|---|---|
| {{NFR-<area>-1}} | {{short title}} | {{quality required}} | {{services, load or population}} | {{metric, unit, statistic and window}} | {{comparator, value and agreement, or Unknown (Q-ID)}} | {{measurement and verification method}} | {{must, should, or not supplied}} | {{requirement source}} | {{BYT area}} | {{Applicable, or Not applicable with reason}} |
| | | | | | | | | | 1 Design and Implementation | |
| | | | | | | | | | 2 Building and distribution | |
| | | | | | | | | | 3 Documentation and training | |
| | | | | | | | | | 4 Testing | |
| | | | | | | | | | 5 Observability | |
| | | | | | | | | | 6 Security and compliance | |
| | | | | | | | | | 7 Performance and KPIs | |
| | | | | | | | | | 8 Resilience and fault tolerance | |
| | | | | | | | | | 9 Release deployment to production | |
| | | | | | | | | | 10 Cost effectiveness | |
| | | | | | | | | | 11 Support and maintenance | |
| | | | | | | | | | 12 Code quality | |
| | | | | | | | | | 13 Agentic AI (Artificial Intelligence) | |

### 3.3 Baselines and Evidence

| ID | Observed baseline and conditions | Sourced proposal, if any | Critical or recovery path | Component / data store | Verification gap |
|---|---|---|---|---|---|
| {{ID}} | {{value, unit, source and window, or Q-ID}} | {{citation; not agreement}} | {{diagram ID, revision and step}} | {{affected elements}} | {{remaining proof}} |

- **Trade-offs:** {{competing IDs, evidence, impact and decision needed}}.

## 4. Gap Analysis

> *Instruction to be removed: Must and should requirements only, one column per requirement ID. Mark tick (compliant), cross (non-compliant: track it), warning (exempt for now), question (to investigate) or N/A.*

| System | {{ID}} | {{ID}} | Comment |
|---|---|---|---|
| {{system}} | {{mark}} | {{mark}} | {{evidence}} |

## 5. Action Plan

| Priority | JIRA Ticket | RID | Summary | System | KPI Target | Phase | Status | Comments |
|---|---|---|---|---|---|---|---|---|
| {{1}} | {{key, or pending}} | {{requirement ID}} | {{action}} | {{system}} | {{target and authority}} | {{phase}} | {{status}} | {{note}} |

## 6. Open Issues

> *Instruction to be removed: Copy the [Open Issues block](_common/open-issues.md) here in full.*

## 7. Contributors

> *Instruction to be removed: Copy the [Contributors block](_common/contributors.md) here in full.*

## 8. Revision History

> *Instruction to be removed: Copy the default variant of the [Revision History block](_common/revision-history.md) here in full.*
