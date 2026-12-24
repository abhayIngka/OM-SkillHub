# System Context Overview - {{system name}}

> *Instruction to be removed: Describe the system as it is observed today, following the Ingka System Context Overview. For a journey across several systems, use the same sections as a Solution Dependency Overview. Never draw proposed elements as current. Replace every placeholder with evidence, `Not applicable` with evidence, or `Unknown (Q-ID)`. Completion check: a reader can retrace the journey, compare each view with its evidence and distinguish confirmed greenfield absences from inaccessible sources.*

| Field | Value |
|---|---|
| Status | {{Draft, Reviewed or Stale}} |
| Version | {{document revision}} |
| Owner | {{responsible role, or Unknown}} |
| Reference | {{Jira key or source ID}} |
| Sources | {{repository revision, documents, environment and access limits}} |
| Context | {{greenfield, extension, replacement, migration, or Unknown (Q-ID)}} |
| Assumptions | {{unverified dependency claims and Q-IDs}} |
| Last updated | {{YYYY-MM-DD}} |
| Next action | {{next hop or integration to confirm}} |

## 1. Background

- **Purpose:** {{why the system exists and its capability boundary}}.
- **Scope:** {{trigger through outcome, requirement IDs and trace rows}}.
- **Environment:** {{confirmed repositories, versions, deployed scope and compatibility obligations}}.

## 2. System Name

> *Instruction to be removed: Use official names from the System Master Catalog (SMC). Record Unknown (Q-ID) instead of inventing a name.*

| SMC attribute | Value | Motivation / comment |
|---|---|---|
| System Master Name | {{official name}} | {{source}} |
| Full Name | {{full name}} | {{source}} |
| Nickname description | {{aliases used by teams}} | {{source}} |

## 3. System Capabilities

### 3.1 System Context Diagram

> *Instruction to be removed: Use C4 System Context, or a System Landscape for several systems. Include a legend. Record views in the diagram catalogue; do not copy their source here.*

| View | Diagram ID and revision | Observed source and environment | Difference from approved future state | Gap |
|---|---|---|---|---|
| {{C4 System Context, Container, Deployment, Integration, Sequence or ER}} | {{catalogue entry}} | {{path, configuration or document section}} | {{decision and affected element, or none}} | {{Q-ID and blocked change}} |

**Diagram key messages:** {{what a reader must notice}}.

### 3.2 System Sequence (Observed Path)

> *Instruction to be removed: One row per hop from entry through services, storage and integrations to the response. For greenfield, describe the integration context instead.*

| Order | Caller to receiver | Input and effect | Data and transaction boundary | Failure behaviour | Evidence | Test and assertion |
|---|---|---|---|---|---|---|
| {{n}} | {{route or event to handler}} | {{validated input and result}} | {{read/write and authority}} | {{propagation or retry}} | {{path:symbol or document section}} | {{test name and what it checks; not an assumed pass}} |

### 3.3 Enterprise Architecture Context

- **Logical components:** {{Architecture Area Logical Model (AALM) components the system implements, with evidence, or Unknown (Q-ID)}}.
- **Business capabilities:** {{capabilities supported and source}}.

## 4. System Integrations

> *Instruction to be removed: API style is Web API, Event API or Data Access API. Integration pattern is Request-Reply, Data Replication, Messaging, Pub-Sub, Modular Frontend, Media Streaming or Other. UI architecture pattern is Modular Frontend or Standalone Application.*

### 4.1 System Integration based on API

| Capability dependency | API provider system | API consumer system | API name | API style | Integration pattern | Status / comment | Evidence |
|---|---|---|---|---|---|---|---|
| {{dependency name}} | {{SMC name}} | {{SMC name}} | {{API name and version}} | {{style}} | {{pattern}} | {{prod, dev or prospect; usage comment}} | {{source and revision}} |

### 4.2 System Integration based on UI

| Capability dependency | UI provider system | UI consumer system | UI name | UI architecture pattern | UI integration method | Status / comment |
|---|---|---|---|---|---|---|
| {{dependency name}} | {{SMC name}} | {{SMC name}} | {{UI name}} | {{pattern}} | {{deep link, embed or launch}} | {{status and evidence}} |

## 5. Dependencies, Data and Gaps

| System or dataset | Owner and trust boundary | Dependency or constraint | Observed vs required | Action and evidence needed |
|---|---|---|---|---|
| {{external service or store}} | {{confirmed owner, or Unknown}} | {{version, quota or coupling}} | {{gap and IDs}} | {{reuse, change or confirm}} |

- **Schema baseline:** {{current keys, uniqueness and nullability; cite both revisions where the ER view and schema disagree}}.
- **Decision conflicts:** {{accepted ADR, contrary evidence, affected path and authority required}}.

## 6. Additional Documentation References

| # | Item | Description | Reference and revision | Remark |
|---|---|---|---|---|
| {{1}} | {{internal structure, design patterns, technology decisions or data model view}} | {{what it covers}} | {{document title, path or ID and revision}} | {{currency or access limit}} |

## 7. Open Issues

> *Instruction to be removed: List only Q-IDs from the project register that affect this document. Do not create a second register.*

| Topic ID | Subject | Description and impact | Blocks | Resp | Status | Prio |
|---|---|---|---|---|---|---|
| {{Q-ID}} | {{short title}} | {{what is unknown and what it changes}} | {{section, check or gate}} | {{responsible for resolution, or Unknown}} | {{Open, Deferred or Answered}} | {{High, Medium or Low}} |

## 8. Contributors

| Role | Name, role and organisation |
|---|---|
| Responsible | {{accountable architect, or Unknown}} |
| Contributors | {{engineers and system owners consulted}} |

## 9. Revision History

| Date | Version | Description | Review and approval | Updated by |
|---|---|---|---|---|
| {{YYYY-MM-DD}} | {{revision}} | {{significant change and reason}} | {{reviewer, outcome and disposition, or pending}} | {{name or agent}} |
