# Solution High Level Design - {{scope}}

> *Instruction to be removed: Ingka Solution High Level Design (EARCH 178950533) with the DIW HLD additions (DIW 1177581728) and EA-Policy-SADP; rules and completion check in [06 Solution architecture](../references/06-solution-architecture.md).*

> *Instruction to be removed: Copy the [document control](_common/document-control.md) block. Add **Approach choice**: options, the Proposed recommendation and the user's choice with its evidence; not final approval.*

## 1. Introduction

- **Purpose:** {{design scope spanning the systems involved}}.
- **Key questions in focus:** {{questions this design answers}}.
- **Scope limitations:** {{exclusions and hard constraints}}.
- **Backlog references:** {{epics and stories}}.

## 2. Solution Design Context

### 2.1 Business Need

| Use case (ID) | Description | Motivation | FR / NFR IDs |
|---|---|---|---|
| {{UC-01: name}} | {{actor, trigger and durable outcome}} | {{business value or process}} | {{IDs}} |

- **Business capabilities and processes:** {{capabilities targeted, with source}}.

### 2.2 Digital Products

- **Digital Products involved:** {{product names, ambitions and roadmap implications, or Unknown (Q-ID)}}.

### 2.3 Architecture Guidance

> *Instruction to be removed: List the Ingka Generic Integration Patterns and API styles (EA-RULE-SADP-IPAPI) first, then other patterns from the [pattern list](../references/cloud-patterns.md).*

| Guidance | Type | Relevance and alignment |
|---|---|---|
| Generic Software Integration Patterns and API Classifications | {{EA standard (EA-RULE-SADP-IPAPI)}} | {{patterns and API styles used, by integration}} |
| {{name and revision}} | {{EA principle, blueprint, enterprise ADR, architecture note, data product guideline or design pattern}} | {{how the design complies, or deviation and Q-ID}} |

### 2.4 Existing System Context

| System | Description / Characteristics |
|---|---|
| {{SMC name}} | {{capabilities, APIs, data, deployment and NFR constraints from the current-state document}} |

## 3. Solution Design

### 3.1 Architecture Principles

| Principle / Rule | Description / Motivation / Implication |
|---|---|
| {{statement <DP.yymmdd-hhmm-nn>}} | {{EA principle highlighted or solution-specific rule; motivation; implication}} |

### 3.2 Design Goals

| Goal | Description / Motivation / Implication / Measurement |
|---|---|
| {{statement <DG.yymmdd-hhmm-nn>}} | {{landscape gap or ambition; effect on design choices; how closure is verified}} |
| {{cost goal <DG.yymmdd-hhmm-nn>}} | {{cost driver and budget source; Measurement: cost per unit and period against the budget}} |

### 3.3 Solution Approach

{{Summary of approach, key decisions and discarded alternatives.}}

### 3.4 Definitions

| Term | Definition | Source |
|---|---|---|
| {{business, capability or data concept}} | {{meaning in this design}} | {{authoritative source, or Q-ID}} |

### 3.5 Logical View

- **Logical Components Overview:** {{AALM components and their capability dependencies, or Conceptual with reason}}.
- **Logical Component Interaction Views:** {{interaction views per significant use case, by diagram ID}}.

### 3.6 Solution Dependency Overview

| View | Diagram ID and revision | Required content | Decision or blocked Q-ID |
|---|---|---|---|
| C4 System Context or System Landscape | {{view}} | {{actors, systems in scope, external systems and capability dependencies}} | {{boundary source}} |
| C4 Container | {{view}} | {{applications, stores and interfaces}} | {{responsibility source}} |
| Deployment | {{view}} | {{approved environments, regions, zones and instances}} | {{hosting decision}} |
| Trust boundaries | {{view}} | {{identity, data classification and enforcement points}} | {{control source}} |

- **Diagram key messages:** {{what a reader must notice}}.
- **References to Solution Sequence Diagrams:** {{per use case, capability-level names, by diagram ID}}.

### 3.7 Responsibilities

| Component | Responsibility and owner | Authoritative data / allowed writers | Trust crossing and contract | Why separate |
|---|---|---|---|---|
| {{name used in diagrams}} | {{one responsibility; owner or Unknown}} | {{data and invariants}} | {{identity, protocol, direction, sync or async}} | {{requirement or isolation benefit}} |

### 3.8 System Integrations

> *Instruction to be removed: API Style is Web API, Event API or Data Access API. Integration Pattern is Request-Reply, Data Replication, Messaging, Pub-Sub, Modular Frontend, Media Streaming or Other. A capability dependency can use several APIs.*

| Capability Dependency | API Provider System | API Consumer System | API Name | API Style | Integration Pattern | API Specification | Status / Comment |
|---|---|---|---|---|---|---|---|
| {{dependency name}} | {{SMC name}} | {{SMC name}} | {{API name}} | {{style}} | {{pattern}} | {{contract ID and version}} | {{prospect, dev or prod; comment}} |

| Capability Dependency | UI Provider System | UI Consumer System | UI Name | UI Architecture Pattern | UI Integration Method | Status / Comment |
|---|---|---|---|---|---|---|
| {{dependency name}} | {{SMC name}} | {{SMC name}} | {{UI name}} | {{Modular Frontend or Standalone Application}} | {{method}} | {{status}} |

- **Reference to System Integration diagrams:** {{per use case, actual API or UI names, by diagram ID}}.

### 3.9 Decisions and Assumptions

| Decision / Assumption | Description | Motivation | Risks |
|---|---|---|---|
| {{statement <SDD.yymmdd-hhmm-nn>}} | {{what is decided; ADR ID if any}} | {{requirement or design goal; the simpler alternative rejected and why}} | {{risk}} |

### 3.10 Data Architecture

- **Data concepts and ownership:** {{data concepts, owning system and permitted writers}}.
- **Data products and contracts:** {{data products used or created and contract IDs}}.

### 3.11 Deployment and Operations

| Logical container | Deployment unit and environment | Network and failure boundary | Scaling / failover evidence |
|---|---|---|---|
| {{Container ID}} | {{confirmed mapping}} | {{zone and allowed crossings}} | {{ADR, configuration or Q-ID}} |

| Failure domain or dependency | Observable effect | Containment / degraded mode | Recovery and data check | Signal and operator action |
|---|---|---|---|---|
| {{zone, store or external system}} | {{affected journey}} | {{fallback or explicit refusal}} | {{restore, reconcile and verify}} | {{SLI, SLO with its NFR ID, alert threshold, dashboard and operator action}} |

- **Service model:** {{application and technical services, production environments and service levels}}.
- **Capacity and resilience:** {{load, headroom, redundancy, RTO and RPO, and evidence gaps}}.
- **Cost:** {{cost drivers; estimate with units and period, its source or Unknown (Q-ID); scaling behaviour of cost with load}}.
- **Change safety:** {{migration order, coexistence, rollout signals and rollback limits}}.
- **Developer experience:** {{local setup, test seams, diagnosis and support cost}}.

### 3.12 Design Justification

> *Instruction to be removed: One row per applicable BYT NFR area (1-13), citing NFR IDs; run the area's checks from the [NFR area checklist](../references/nfr-area-checklist.md). Mark an area Not applicable with its reason.*

| FR / NFR and trace row | Decision / ADR | Mechanism and component | Budget or invariant | Verification and evidence gap |
|---|---|---|---|---|
| 1 Design and Implementation: {{NFR IDs}} | {{choice and trade-off}} | {{how the design works}} | {{limit, unit or rule}} | {{planned check vs observed evidence}} |
| 2 Building and distribution | | | | |
| 3 Documentation and training | | | | |
| 4 Testing | | | | |
| 5 Observability | | | | |
| 6 Security and compliance | | | | |
| 7 Performance and KPIs | | | | |
| 8 Resilience and fault tolerance | | | | |
| 9 Release deployment to production | | | | |
| 10 Cost effectiveness | | | | |
| 11 Support and maintenance | | | | |
| 12 Code quality | | | | |
| 13 Agentic AI | | | | |
| {{FR ID and scenario}} | | | | |

### 3.13 Conclusions & Recommendations

- **Key conclusions:** {{summary of key conclusions and decisions}}.
- **Next steps:** {{next ADRs, reviews or experiments}}.
- **Revisit as the system grows:** {{trigger, threshold or date and the decision to revisit}}.

## 4. Open Issues

> *Instruction to be removed: Copy the [Open Issues block](_common/open-issues.md) here in full.*

## 5. Contributors

> *Instruction to be removed: Copy the [Contributors block](_common/contributors.md) here in full.*

## 6. Revision History

> *Instruction to be removed: Copy the default variant of the [Revision History block](_common/revision-history.md) here in full.*
