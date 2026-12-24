# Solution High Level Design - {{scope}}

> *Instruction to be removed: Follow the Ingka Solution High Level Design structure and the Solution Architecture Design Policy (EA-Policy-SADP). Use official System Master Catalog (SMC) names. A logical model not aligned with the Architecture Area Logical Model (AALM) is conceptual; label it so. Record every view in the diagram catalogue and refer to it by ID and revision. Completion check: the required views have checks against their exact revisions, names and flows agree, logical and runtime boundaries are distinct, every choice traces to evidence, and remaining risks and the early review state are visible.*

| Field | Value |
|---|---|
| Status | {{Draft, Reviewed or Stale}} |
| Version | {{design revision}} |
| Owner | {{responsible solution architect or lead engineer, or Unknown}} |
| Reference | {{Jira epic or backlog reference}} |
| Sources | {{PRD, current state, NFRs, decisions and exact revisions}} |
| Approach choice | {{options, Proposed recommendation, the user's choice and its evidence; not final approval}} |
| Assumptions | {{unconfirmed dependency or capacity claims and Q-IDs}} |
| Last updated | {{YYYY-MM-DD}} |
| Next action | {{next ADR, revision or review}} |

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

| Guidance | Type | Relevance and alignment |
|---|---|---|
| {{name and revision}} | {{EA principle, blueprint, enterprise ADR, architecture note or data product guideline}} | {{how the design complies, or deviation and Q-ID}} |

### 2.4 Existing System Context

| System (SMC name) | Description / characteristics |
|---|---|
| {{system}} | {{capabilities, APIs, data, deployment and NFR constraints from the current-state document}} |

## 3. Solution Design

### 3.1 Architecture Principles

| Principle (ID) | Description / motivation / implication |
|---|---|
| {{DP-01: statement}} | {{EA principle highlighted or solution-specific rule}} |

### 3.2 Design Goals

| Design goal (ID) | Motivation | Implication | Measurement |
|---|---|---|---|
| {{DG-01: statement}} | {{landscape gap or ambition}} | {{effect on design choices}} | {{how closure is verified}} |

### 3.3 Solution Approach

{{Summary of approach, key decisions and discarded alternatives.}}

### 3.4 Definitions

| Term | Definition | Source |
|---|---|---|
| {{business, capability or data concept}} | {{meaning in this design}} | {{authoritative source, or Q-ID}} |

### 3.5 Logical View

- **Logical components:** {{AALM components and their capability dependencies, or Conceptual with reason}}.
- **Logical component interactions:** {{interaction views per significant use case, by diagram ID}}.

### 3.6 Solution Dependency Overview

| View | Diagram ID and revision | Required content | Decision or blocked Q-ID |
|---|---|---|---|
| C4 System Context or System Landscape | {{view}} | {{actors, systems in scope, external systems and capability dependencies}} | {{boundary source}} |
| C4 Container | {{view}} | {{applications, stores and interfaces}} | {{responsibility source}} |
| Deployment | {{view}} | {{approved environments, regions, zones and instances}} | {{hosting decision}} |
| Trust boundaries | {{view}} | {{identity, data classification and enforcement points}} | {{control source}} |

**Diagram key messages:** {{what a reader must notice}}.

### 3.7 Responsibilities

| Component | Responsibility and owner | Authoritative data / allowed writers | Trust crossing and contract | Why separate |
|---|---|---|---|---|
| {{name used in diagrams}} | {{one responsibility; owner or Unknown}} | {{data and invariants}} | {{identity, protocol, direction, sync or async}} | {{requirement or isolation benefit}} |

### 3.8 System Integrations

> *Instruction to be removed: API style is Web API, Event API or Data Access API. Integration pattern is Request-Reply, Data Replication, Messaging, Pub-Sub, Modular Frontend, Media Streaming or Other. A capability dependency can use several APIs.*

| Capability dependency | API provider system | API consumer system | API name | API style | Integration pattern | API specification | Status / comment |
|---|---|---|---|---|---|---|---|
| {{dependency name}} | {{SMC name}} | {{SMC name}} | {{API name}} | {{style}} | {{pattern}} | {{contract ID and version}} | {{prospect, dev or prod; comment}} |

| Capability dependency | UI provider system | UI consumer system | UI name | UI architecture pattern | UI integration method | Status / comment |
|---|---|---|---|---|---|---|
| {{dependency name}} | {{SMC name}} | {{SMC name}} | {{UI name}} | {{Modular Frontend or Standalone Application}} | {{method}} | {{status}} |

- **Solution sequence diagrams:** {{per use case, capability-level names, by diagram ID}}.
- **Integration scenario diagrams:** {{per use case, actual API or UI names, by diagram ID}}.

### 3.9 Decisions and Assumptions

| Decision / assumption (ID) | Description | Motivation | Risks | ADR |
|---|---|---|---|---|
| {{SDD-01: statement}} | {{what is decided}} | {{requirement or design goal}} | {{risk}} | {{ADR ID, or none}} |

### 3.10 Data Architecture

- **Data concepts and ownership:** {{data concepts, owning system and permitted writers}}.
- **Data products and contracts:** {{data products used or created and contract IDs}}.

### 3.11 Deployment and Operations

| Logical container | Deployment unit and environment | Network and failure boundary | Scaling / failover evidence |
|---|---|---|---|
| {{Container ID}} | {{confirmed mapping}} | {{zone and allowed crossings}} | {{ADR, configuration or Q-ID}} |

| Failure domain or dependency | Observable effect | Containment / degraded mode | Recovery and data check | Signal and operator action |
|---|---|---|---|---|
| {{zone, store or external system}} | {{affected journey}} | {{fallback or explicit refusal}} | {{restore, reconcile and verify}} | {{alert threshold and action}} |

- **Service model:** {{application and technical services, production environments and service levels}}.
- **Capacity and resilience:** {{load, headroom, redundancy, RTO and RPO, and evidence gaps}}.
- **Change safety:** {{migration order, coexistence, rollout signals and rollback limits}}.
- **Developer experience:** {{local setup, test seams, diagnosis and support cost}}.

### 3.12 Design Justification

| FR / NFR and trace row | Decision / ADR | Mechanism and component | Budget or invariant | Verification and evidence gap |
|---|---|---|---|---|
| {{ID and scenario}} | {{choice and trade-off}} | {{how the design works}} | {{limit, unit or rule}} | {{planned check vs observed evidence}} |

## 4. Open Issues

> *Instruction to be removed: List only Q-IDs from the project register that affect this document. Do not create a second register.*

| Topic ID | Subject | Description and impact | Blocks | Resp | Status | Prio |
|---|---|---|---|---|---|---|
| {{Q-ID}} | {{short title}} | {{what is unknown and what it changes}} | {{section, check or gate}} | {{responsible for resolution, or Unknown}} | {{Open, Deferred or Answered}} | {{High, Medium or Low}} |

## 5. Contributors

| Role | Name, role and organisation |
|---|---|
| Responsible for Solution Design | {{name, or Unknown}} |
| Architects and engineers involved | {{names and roles}} |
| Requirement SMEs and other expertise | {{names and roles}} |

## 6. Revision History

| Date | Version | Description | Review and approval | Updated by |
|---|---|---|---|---|
| {{YYYY-MM-DD}} | {{revision}} | {{significant change and reason}} | {{user feedback, independent early review and rechecks, or pending}} | {{name or agent}} |
