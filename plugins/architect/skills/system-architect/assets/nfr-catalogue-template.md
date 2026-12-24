# Non-Functional Requirements - {{system or service}}

> *Instruction to be removed: Define measurable NFRs in the Ingka NFR format. Consider all areas: design and implementation, build and distribution, documentation and training, testing, observability, security and compliance, performance and KPIs, resilience and fault tolerance (including RTO and RPO), release deployment, cost effectiveness, support and maintenance, code quality and agentic AI, plus availability, scalability, consistency, privacy, retention and accessibility. Keep observed, agreed and proposed values distinct. Team default values are not agreed targets. Completion check: every applicable area maps to a flow and a measurement definition or a named gap; a missing target still blocks dependent decisions.*

| Field | Value |
|---|---|
| Status | {{Draft, Reviewed or Stale}} |
| Version | {{catalogue revision}} |
| Owner | {{responsible role, or Unknown}} |
| Reference | {{PRD IDs, agreements and Jira key}} |
| Sources | {{agreements, baseline reports, environments and revisions}} |
| Reviewers | {{Product Owner and team, or pending}} |
| Assumptions | {{unverified workload claims and Q-IDs}} |
| Last updated | {{YYYY-MM-DD}} |
| Next action | {{next measurement or decision}} |

## 1. Introduction

- **Scope:** {{services and journeys covered}}.
- **Operating envelope:** {{normal and peak volume, growth and payload sizes with sources, or Q-IDs}}.
- **Applying the catalogue:** {{new work: all relevant requirements apply; existing components: non-compliance becomes tracked technical debt. Review with the Product Owner}}.

## 2. Stakeholder Scenarios

| Stakeholder | Scenario of use |
|---|---|
| {{role}} | {{stimulus, environment and expected response}} |

## 3. Requirements

> *Instruction to be removed: One NFR ID per independently verifiable outcome. Separate latency percentiles, availability windows, RTO and RPO. Applicable is Yes, or No with a reason.*

| NFR ID | Area | Requirement | Scope | Measurement | Target value and authority | Applicable | MoSCoW | Verification method | Comment |
|---|---|---|---|---|---|---|---|---|---|
| {{NFR-01}} | {{area}} | {{quality required}} | {{services, load or population}} | {{metric, unit, statistic and window}} | {{comparator, value, unit and agreement, or Unknown (Q-ID)}} | {{Yes or No and reason}} | {{priority if supplied}} | {{data source, procedure and pass rule}} | {{note}} |

## 4. Baselines and Evidence

| NFR ID | Observed baseline and conditions | Sourced proposal, if any | Critical or recovery path | Component / data store | Verification gap |
|---|---|---|---|---|---|
| {{ID}} | {{value, unit, source and window, or Q-ID}} | {{proposal citation; not agreement}} | {{diagram ID, revision and step}} | {{affected elements}} | {{check ID and remaining proof}} |

## 5. Gap Analysis and Action Plan

> *Instruction to be removed: Consider Must and Should requirements. Compliance is Compliant, Non-compliant, Exempt, To investigate or Not applicable.*

| Priority | NFR ID | System | Compliance | Action and tracking reference | Phase | Status |
|---|---|---|---|---|---|---|
| {{1}} | {{ID}} | {{system}} | {{state and evidence}} | {{action and Jira key, or pending}} | {{phase}} | {{status}} |

**Trade-offs:** {{competing NFR IDs, evidence, impact and decision needed}}.

## 6. Open Issues

> *Instruction to be removed: List only Q-IDs from the project register that affect this document. Do not create a second register.*

| Topic ID | Subject | Description and impact | Blocks | Resp | Status | Prio |
|---|---|---|---|---|---|---|
| {{Q-ID}} | {{short title}} | {{what is unknown and what it changes}} | {{section, check or gate}} | {{responsible for resolution, or Unknown}} | {{Open, Deferred or Answered}} | {{High, Medium or Low}} |

## 7. Contributors

| Role | Name, role and organisation |
|---|---|
| Responsible | {{accountable architect, or Unknown}} |
| Contributors | {{engineers, Product Owner and specialists consulted}} |

## 8. Revision History

| Date | Version | Description | Review and approval | Updated by |
|---|---|---|---|---|
| {{YYYY-MM-DD}} | {{revision}} | {{significant change; which targets, if any, were agreed and by whom}} | {{reviewer, outcome and disposition, or pending}} | {{name or agent}} |
