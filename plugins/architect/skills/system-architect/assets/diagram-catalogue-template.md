# Diagram Catalogue - {{project and scope}}

> *Instruction to be removed: Keep one entry per view and revision, using Ingka software dependency view types. Every existing view has exactly one editable source. Record exclusions and blocked requests even when no source exists. A render does not prove visual or semantic correctness. Completion check: each required view has a reasoned action and checks against its exact revision, and pending work and approval state are distinguishable.*

| Field | Value |
|---|---|
| Status | {{Draft, Reviewed or Stale}} |
| Version | {{catalogue revision}} |
| Owner | {{responsible architect, or Unknown}} |
| Reference | {{Jira key or project ID}} |
| Sources | {{approved and working design revisions, standards, register and trace table}} |
| Mermaid MCP | {{permitted endpoint and classification basis, supported operations, types and export formats, privacy limits, or unavailable}} |
| Last updated | {{YYYY-MM-DD}} |
| Next action | {{first unsupported view or check and evidence needed}} |

## 1. View Types

> *Instruction to be removed: Reference table. Choose the Ingka view type first, then the matching Mermaid pattern. Every view needs a legend and official SMC system names.*

| Ingka view type | Purpose | Mermaid pattern |
|---|---|---|
| C4 System Context | One system, its users and external systems | C4 System Context |
| C4 System Landscape (Solution Dependency) | Capability dependencies across several systems for a solution scope | C4 System Context |
| C4 Container | Containers or subsystems within one system | C4 Container |
| C4 Component / Code | Inside one significant container | C4 Component, Code |
| Logical Component Dependency | AALM logical components and capability dependencies | C4-style flowchart |
| Software Data Flow | Data concept dependencies and direction | Software Data Flow and Trust Boundary |
| Software Integration | Actual API or UI invocations between systems | Software Data Flow and Trust Boundary |
| Solution / Integration Sequence | Capability-level or API-level interaction for a use case | Sequence |
| Deployment | Runtime instances, environments and zones | Deployment |
| Business Workflow / State | Process, activity or lifecycle | Business Workflow, State Transitions |
| Logical Data Model | Entities and relationships | Logical Data Model (ER) |

## 2. View Inventory

| Stage | Diagram ID and title | Ingka view type and scope | As-is / to-be / option | Action and reason | Canonical source location | Revision and status | Requirement / NFR IDs | ADR and Q-IDs |
|---|---|---|---|---|---|---|---|---|
| {{stage IDs}} | {{stable ID and title}} | {{type, boundary or journey; note fallback}} | {{one designation}} | {{Create, Update, Reuse, Blocked or Not applicable, with basis}} | {{one .mmd file or document block, or reason absent}} | {{working revision and state}} | {{IDs}} | {{IDs}} |

## 3. Verification Evidence

> *Instruction to be removed: Record passed, failed or not checked for each, against the exact input revision.*

| Diagram ID and revision | Syntax | Rendering | Visual readability | Architectural meaning | Available render / export | Outstanding action |
|---|---|---|---|---|---|---|
| {{ID and revision}} | {{MCP result}} | {{MCP result}} | {{inspection, labels and layout}} | {{reviewer, sources and reconciled relationships}} | {{local or approved private reference and format, or none}} | {{blocked check and reason}} |

## 4. Open Issues

> *Instruction to be removed: List only Q-IDs from the project register that affect these views. Do not create a second register.*

| Topic ID | Subject | Description and impact | Blocks | Resp | Status | Prio |
|---|---|---|---|---|---|---|
| {{Q-ID}} | {{short title}} | {{what is unknown and what it changes}} | {{view or check}} | {{responsible for resolution, or Unknown}} | {{Open, Deferred or Answered}} | {{High, Medium or Low}} |

## 5. Revision History

| Date | Version | Diagram IDs and semantic change | Affected elements, contracts and schemas; stale references | Review and approval | Updated by |
|---|---|---|---|---|---|
| {{YYYY-MM-DD}} | {{previous to current revision}} | {{trigger, what changed and why}} | {{linked IDs; out-of-scope stale items}} | {{reviewed revision and separate approval, or pending}} | {{name or agent}} |
