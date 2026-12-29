# System Context Overview - {{system name}}

> *Instruction to be removed: Ingka System Context Overview (EARCH 817052926), as observed today; for a solution scope add the Solution Dependency Overview parts (EARCH 817063697). Rules and completion check in [02 Current state](../references/02-current-state-analysis.md).*

> *Instruction to be removed: Copy the [document control](_common/document-control.md) block. Add **Context**: greenfield, extension, replacement, migration, or Unknown (Q-ID).*

## 1. Background

- **Purpose:** {{why the system exists and its capability boundary}}.
- **Scope:** {{trigger through outcome, requirement IDs and trace rows}}.
- **Environment:** {{confirmed repositories, versions, deployed scope and compatibility obligations}}.

## 2. System Name

> *Instruction to be removed: Official System Master Catalog (SMC) names only; write Unknown (Q-ID) instead of inventing one.*

| SMC Attribute | Value | Motivation / Comment |
|---|---|---|
| System Master Name | {{official name}} | {{source}} |
| Full Name | | |
| Nickname Description | | |

## 3. System Capabilities

### 3.1 System Context Diagram

> *Instruction to be removed: C4 System Context (Alt 1) or Ingka EA notation (Alt 2), or a System Landscape for several systems, with a legend. Record views in the [catalogue](diagram-catalogue-template.md); do not copy their source here.*

| View | Diagram ID and revision | Observed source and environment | Difference from approved future state | Gap |
|---|---|---|---|---|
| {{view type}} | {{catalogue entry}} | {{path, configuration or section}} | {{decision and element, or none}} | {{Q-ID}} |

**Diagram key messages:** {{what a reader must notice}}.

### 3.2 References to System Sequence Diagrams

> *Instruction to be removed: Link each sequence view, then trace the observed path, one row per hop from entry to response; for greenfield describe the integration context instead.*

- **Sequence diagrams:** {{use case or scenario: diagram ID and revision}}.

| Order | Caller to receiver | Input and effect | Data and transaction boundary | Failure behaviour | Evidence | Test and assertion |
|---|---|---|---|---|---|---|
| {{n}} | {{route or event to handler}} | {{input and result}} | {{read/write and authority}} | {{propagation or retry}} | {{path:symbol or section}} | {{test name and what it checks}} |

### 3.3 Enterprise Architecture Context

- **Logical components:** {{Architecture Area Logical Model (AALM) components implemented, with evidence, or Unknown (Q-ID)}}.
- **Business capabilities:** {{capabilities supported and source}}.

### 3.4 Software Capabilities

> *Instruction to be removed: Solution scope only (Solution Dependency Overview, EARCH 817063697); otherwise write Not applicable.*

| System | Software Capability | Description | Comment |
|---|---|---|---|
| {{SMC name}} | {{capability name}} | {{capability description}} | {{usage, technology or roadmap}} |

## 4. System Integrations

> *Instruction to be removed: API Style is Web API, Event API or Data Access API. Integration Pattern is Request-Reply, Data Replication, Messaging, Pub-Sub, Modular Frontend, Media Streaming or Other. UI Architecture Pattern is Modular Frontend or Standalone Application. Status / Comment holds prod, dev or prospect, the comment and its evidence source.*

### 4.1 System Integration based on API

| Capability Dependency | API Provider System | API Consumer System | API Name | API Style | Integration Pattern | Status / Comment |
|---|---|---|---|---|---|---|
| {{dependency name}} | {{SMC name}} | {{SMC name}} | {{API name and version}} | {{style}} | {{pattern}} | {{status; comment; evidence}} |

### 4.2 System Integration based on UI

| Capability Dependency | UI Provider System | UI Consumer System | UI Name | UI Architecture Pattern | UI Integration Method | Status / Comment |
|---|---|---|---|---|---|---|
| {{dependency name}} | {{SMC name}} | {{SMC name}} | {{UI name}} | {{pattern}} | {{deep link, embed or launch}} | {{status; evidence}} |

### 4.3 Reference to System Integration Diagrams

- {{use case or scenario: diagram ID and revision}}.

### 4.4 Enterprise Architecture Context

- {{integrations in the Architecture Area logical model and Business APIs, with evidence, or Unknown (Q-ID)}}.

## 5. Dependencies, Data and Gaps

> *Instruction to be removed: Mark each gap `[TODO]` (evidence still to collect) or `[ASK USER]` (needs an answer); every marker gets a register Q-ID.*

| System or dataset | Owner and trust boundary | Dependency or constraint | Observed vs required | Action and evidence needed |
|---|---|---|---|---|
| {{external service or store}} | {{owner, or Unknown}} | {{version, quota or coupling}} | {{gap and IDs}} | {{reuse, change or confirm}} |

- **Evidence checklist:** {{repositories, IaC, runbooks, dashboards, SMC entries and interviews: each inspected, unavailable or not applicable}}.
- **Documentation versus reality:** {{documented behaviour that differs from what was observed, citing both}}.
- **IaC versus live environment:** {{drift between declared and deployed configuration, by environment}}.
- **Tech debt and concerns:** {{item, impact and Q-ID}}.
- **Schema baseline:** {{keys, uniqueness and nullability; cite both revisions where the ER view and schema disagree}}.
- **Decision conflicts:** {{accepted ADR, contrary evidence, affected path and authority required}}.

## 6. Additional Documentation References

> *Instruction to be removed: List every evidence source inspected, including repositories, IaC, runbooks, dashboards, SMC entries and interview notes.*

| # | Item | Description | Link | Remark |
|---|---|---|---|---|
| {{1}} | {{internal structure, design patterns, technology decisions or data model view}} | {{what it covers}} | {{plain-text ID, title, path and revision}} | {{currency or access limit}} |

## 7. Open Issues

> *Instruction to be removed: Copy the [Open Issues block](_common/open-issues.md) here in full.*

## 8. Contributors

> *Instruction to be removed: Copy the [Contributors block](_common/contributors.md) here in full.*

## 9. Revision History

> *Instruction to be removed: Copy the default variant of the [Revision History block](_common/revision-history.md) here in full.*
