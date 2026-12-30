# Diagram Catalogue - {{project and scope}}

> *Instruction to be removed: One entry per view and revision; rules and completion check in the [Mermaid lifecycle](../references/mermaid-lifecycle.md).*

> *Instruction to be removed: Copy the [document control](_common/document-control.md) block; omit Assumptions. Add **Mermaid MCP** (permitted endpoint and classification basis, operations, types, export formats, saveable render file yes or no, approved local fallback renderer, privacy limits, or unavailable) and **Confluence attachment capability** (list, upload or new version, read page images, download to verify: each available or missing, per [Diagram attachments](../references/confluence-publishing.md#diagram-attachments)).*

## 1. View Types

> *Instruction to be removed: Reference table from the Ingka Software Dependency Draw.IO templates (EARCH 150643772). Choose the view type first, then its pattern, and apply the [view-type rules](../references/mermaid-lifecycle.md#3-maintain-one-editable-source) for variants, layers, naming, notation, legend and Draw.IO references. Ingka accepts Mermaid, PlantUML or ArchiMate for interaction views. Status is the variant's Ingka standing.*

| Ingka template family (Draw.IO file) | Variant | Purpose | Layers / options | Mermaid pattern | Status |
|---|---|---|---|---|---|
| C4 Diagrams (`Digital-Template-SoftwareDependencyModelling-C4`) | 1 C4 System Context Diagram | One system, its users and external systems; Alt 1 C4 notation or Alt 2 Ingka EA notation (System Context Overview) | Ingka C4 extension System Group | C4 System Context (Level 1) | Standard |
| | 2 C4 System Landscape Diagram | Capability dependencies between systems for a solution scope; Alt 2 is the Solution Dependency diagram in Ingka notation | — | System Landscape | Standard |
| | 3 C4 Container Diagram | Capability dependencies between containers in one system and towards other systems | — | C4 Container (Level 2) | Standard |
| Software Data Flow Relation (`Digital-Template-SoftwareDependencyModelling`) | 1 Software Data Flow | Data relations named by Data Concept or Data Entity | Optional use-case sequence layer | Software Data Flow and Trust Boundary | Standard |
| | 2 Software Data Flow - Extended | Data Concept dependencies with APIs, persisted data and runtime location | API design layer; runtime location layer | Software Data Flow - Extended | Standard |
| | 3 Software Collaboration | Ordered collaboration steps for one use case, reusing the data-flow base | Use Case layers | Software Collaboration and Integration Collaboration | Standard |
| | 4. Software Capability Dependency | C4 (UML) style dependency notation | — | C4-Style Flowchart | Standard |
| | 5. Software Data Dependency - Customer Journey | Collaboration for one customer-journey interaction | Optional Swimlane layer for domain or ownership | Customer Journey (Swimlanes) | Standard |
| | 6. Software Sequence - Draw.IO / 7. Software Sequence - PlantUML | Ordered collaboration steps across software boundaries | — | Sequence | Standard |
| Software Integration (`Digital-Template-SoftwareIntegrationModelling`) | 1 Software Integration Dependency | Actual or abstract API invocations between systems | — | Software Data Flow and Trust Boundary, API names on edges | Standard |
| | 2 Software Integration Collaboration | Ordered API invocations for a use case | — | Software Collaboration and Integration Collaboration, or Sequence | Standard |
| Logical Software Dependency (`Digital-Template-LogicalSoftwareModelling`) | 1. Logical Component Capability Dependency | Capability dependencies between logical components, EA Logical View colour scheme | — | Logical Component (EA Logical View) | Standard; placeholder colours (pattern limitation) |
| | 2. Logical Component Collaboration Diagram | Collaboration sequence for a use case | Use-case layers | Logical Component (EA Logical View), numbered edges | Standard |
| | 3. Logical Component Data Flow | Direction of data flow, using Data Concepts or Logical Data Entities | — | Logical Component (EA Logical View), data-flow edges | Standard |
| | 4. Logical Component Sequence Diagram (based on PlantUML) | Interaction sequence | — | Sequence | Standard |
| Architecture Area dependencies (`Digital-Template-ArchitectureArea-LogicalModel`) | 1 AA Logical Components - Software Capability Dependency | Standard AA content; data dependencies between AAs are input to the scope of Business APIs | System cross reference view; Make or Buy view | AA Capability Dependency | **Recommended** |
| | 2 AA Logical Components - Data Flow Dependency | Earlier way of documenting AA content | Same layers as variant 1 | AA Capability Dependency, data-flow edges | **Previous standard**: maintain existing content only |
| | 3 AA Logical Business APIs | AA components and Data Concepts that provide Logical Business APIs, optionally with the implementing systems | — | AA Logical Business APIs | Standard |
| | 3 AA Capability Dependency | Dependencies across AA boundaries, named by Logical Business API Group or Logical Business API | — | AA Capability Dependency | Standard |
| | 4 AA Sequence Diagram (based on PlantUML) | Sequence across AA boundaries | — | Sequence | Standard |
| Supporting (no Draw.IO family) | C4 Component / Code | Inside one significant container | — | C4 Component (Level 3), Code (Level 4) | Supporting |
| | C4 Dynamic | Numbered interactions in C4 notation for a collaboration view | — | C4 Dynamic | Supporting |
| | Business Workflow / State | Process, activity or lifecycle | — | Business Workflow and Activity, State Transitions | Supporting |
| | Logical Data Model (ER) | Entities and relationships | — | Logical Data Model (ER) | Supporting |
| | Deployment | Runtime instances, environments and zones | — | Deployment | Supporting |

## 2. View Inventory

| Stage | Diagram ID and title | Base view | Ingka view type and scope | Draw.IO template / page | As-is / to-be / option | Action and reason | Canonical source location | Revision and status | Requirement / NFR IDs | ADR and Q-IDs |
|---|---|---|---|---|---|---|---|---|---|---|
| {{stage IDs}} | {{stable ID and title}} | {{base diagram ID for a layer view, or none}} | {{family, variant and layer; Alt 1 or Alt 2 notation; boundary or journey; note fallback}} | {{Draw.IO file and page; a Mermaid view is not the Draw.IO original}} | {{one designation}} | {{Create, Update, Reuse, Blocked or Not applicable, with basis}} | {{one .mmd file or document block, or reason absent}} | {{working revision and state}} | {{IDs}} | {{IDs}} |

## 3. Verification Evidence

> *Instruction to be removed: Record passed, failed or not checked for each, against the exact input revision.*

| Diagram ID and revision | Syntax | Rendering | Visual readability | Architectural meaning | Render file / export (MCP or approved local renderer; size, SHA-256) | Outstanding action |
|---|---|---|---|---|---|---|
| {{ID and revision}} | {{MCP result}} | {{MCP result}} | {{inspection, labels and layout}} | {{reviewer, sources and reconciled relationships}} | {{file, format, renderer, size and hash, or none}} | {{blocked check and reason}} |

## 4. Publication

> *Instruction to be removed: One row per image published through the [Diagram attachments](../references/confluence-publishing.md#diagram-attachments) procedure. Record an approved placeholder as an exception with its Q-ID.*

| Diagram ID and revision | Published image (file, format, attachment ID/version) | Page ID and version | Upload consent (preview ref, date) | Confluence verified (Y/N, date, method) | Exception (Q-ID) |
|---|---|---|---|---|---|
| {{ID and revision}} | {{DGM-xx-yy.png, PNG, attachment ID and version}} | {{page ID and version}} | {{preview reference and date}} | {{Y or N, date, read-back method}} | {{Q-ID, or none}} |

## 5. Open Issues

> *Instruction to be removed: Copy the [Open Issues block](_common/open-issues.md) here in full.*

## 6. Revision History

| Date | Version | Diagram IDs and semantic change | Affected elements, contracts and schemas; stale references | Review and approval | Updated by |
|---|---|---|---|---|---|
| {{YYYY-MM-DD}} | {{previous to current revision}} | {{trigger, what changed and why}} | {{linked IDs; out-of-scope stale items}} | {{reviewed revision and separate approval, or pending}} | {{name or agent}} |
