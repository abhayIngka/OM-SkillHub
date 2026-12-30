# Diagram catalogue and Mermaid lifecycle

Use this procedure for every stage's views, including focused creation, updates, read-only checks and handoff. Follow [discovery and impact analysis](discovery.md) first. Local drafting works without a running server. Mermaid MCP is the validation and rendering integration.

## 1. Decide per view

Use one [project catalogue](../assets/diagram-catalogue-template.md). Record a separate action and reason for **each** required view, including ones not drawn. For a focused request, cover that scope and its dependencies, not all twelve stages.

| Action | Use when | Record |
|---|---|---|
| Create | The view is needed, supported by evidence and absent | New stable diagram ID and canonical location |
| Update | An existing view needs a supported change | Same ID, baseline, new working revision and semantic delta |
| Reuse | The current view already covers this scope | Link to the exact source revision and applicable check evidence |
| Blocked | Evidence, authority or access is missing or conflicting | Q-ID, affected scope and the evidence needed; never guess |
| Not applicable | Positive evidence excludes this view from scope | Source and reason, not a missing input |

Do not confuse the action with check status. A created draft can have a blocked verification check. Reuse unchanged evidence only for the exact source and relevant environment. For review-only work, describe proposed actions without changing the source, catalogue or register. **Catalogue completion check:** each required view has a reasoned action and checks against its exact revision, and pending work and approval state are distinguishable.

## 2. Establish permitted capabilities

Discover the configured Mermaid MCP server and inspect the actual operations, input schemas, supported diagram types, output and export formats, privacy behavior and permissions **before use**. Record capabilities and limitations, not credentials. Never invent a tool name, server capability or successful call.

Confirm the endpoint is organization-approved for the data classification and that the operation does not publish, upload to a chart library or create public share links. If that cannot be confirmed, do not transmit. Never send secrets or production records. Never send restricted architecture to an unapproved service. Disabling link shortening alone does not establish privacy.

| Capability evidence | Action |
|---|---|
| Approved endpoint supports the native type | Use the native Mermaid type and supported validation/render operation(s). |
| Native C4 is unsupported but approved `flowchart` rendering is available | Use a **C4-style flowchart (fallback)** labeled with the level or deployment view. Preserve equivalent actors, nested boundaries, directions and relationships. Record the fallback in the catalogue. |
| MCP unavailable, disallowed, failed or no supported representation | Keep the editable source as **Draft - MCP verification pending**. State the limitation and block the required check. Do not use a public renderer. |

Missing evidence of capability is not evidence of support. An error is not a reason to change the design or declare a different type supported.

Record whether the render operation returns a file you can save. An inline image or an edit link is not a saveable file. Never open, share or publish an edit or share link that an operation returns. Record which local renderer, such as `mmdc` installed on the workstation, is approved as the fallback for producing [attachment files](confluence-publishing.md#diagram-attachments) from the same source. Record both in the catalogue's Mermaid MCP row.

## 3. Maintain one editable source

Use a `.mmd` file or **one** fenced `mermaid` block per diagram, following project conventions. Link that location everywhere else. Derive every preview or permitted export from it; never maintain competing copies. Preserve the approved revision in history. An as-is view, to-be view and competing option have distinct IDs; never replace an as-is view with a proposal.

Record ID, title, scope, as-is/to-be/option designation, source location, revision, status and links to requirements, NFRs, ADRs and questions. Label actors, responsibilities, boundaries, directions, relationships and known protocols consistently across views. Keep one purpose per diagram. Annotate gaps with Q-IDs outside any unconfirmed relationship.

**Ingka view types.** Choose the view type in the [catalogue](../assets/diagram-catalogue-template.md) first, then its Mermaid pattern:

- Prefer the recommended variant. Use a previous-standard variant only to update existing content, and record why.
- **Layers.** Mermaid has no layers. Model each Draw.IO layer or view as its own diagram ID derived from a base view, for example `DGM-02-03` and `DGM-02-03-UC1`, and record the base view in the catalogue. Show overlays with the shared `classDef` styles `make`, `buy`, `api`, `persisted` and `runtime-<zone>`, and explain them in the legend.
- **Naming.** Use official SMC system names. Name data relations by Data Concept or Data Entity, and capability relations by Logical Business API Group or Logical Business API. Show a System Group as a labelled boundary.
- **Notation.** Record whether each view uses C4 notation (Alt 1) or Ingka EA notation (Alt 2). A legend is mandatory: end every diagram with one `Legend:` line that names each shape, line style, colour class and numbering used; it becomes the figure caption on publication.
- **Draw.IO equivalent.** Record the Draw.IO template and page each view corresponds to. Never present a Mermaid view as the Draw.IO original. Ingka accepts Mermaid, PlantUML or ArchiMate for interaction views (Solution High Level Design template).
- Give **Dependency** and **Collaboration** variants different diagram IDs, even on the same base view.

Use the relevant [Mermaid type template](../assets/mermaid-diagram-types-template.md):

| View | Syntax and scope |
|---|---|
| C4 Level 1 / System Landscape / Level 2 | `C4Context` for actors, systems and System Groups; `C4Container` for logical applications and stores |
| C4 Level 3 / Level 4 | `C4Component` inside a significant container; `classDiagram` only for justified code or interface detail |
| C4 Dynamic | `C4Dynamic` for numbered interactions in C4 notation |
| Deployment | `C4Deployment` for runtime nodes and deployed instances, not logical containment |
| Ingka EA notation views (Software Data Flow, Integration, Collaboration, Customer Journey, Logical Component, Architecture Area) and business, activity, trust or lineage flows | `flowchart` with labelled boundaries, numbered edges for collaboration and `classDef` overlays |
| Interaction or state | `sequenceDiagram` for ordered exchanges; `stateDiagram-v2` for guarded transitions |
| Logical data | `erDiagram` with confirmed relationships and optionality; not a substitute for a physical schema |

## 4. Validate the exact revision

1. On creation or change, pass the **exact canonical source** to the approved Mermaid MCP validation and rendering operations. Use combined validation/rendering only when documented. Record the input revision, operation, result and private or local render reference, if any.
2. Correct syntax or layout issues without changing meaning. After any source edit, repeat validation and rendering of the final revision. If the operation still fails, apply the pending status above. Never present an earlier image as current.
3. Record four independent results: **syntax**, **rendering**, **visual readability** and **architectural meaning**. Include evidence for each. Inspect the render when possible for clipped labels, overlap, direction and legibility. If unable to inspect it, mark readability unchecked and request a human check; never infer it from render success.
4. Compare actors, ordering, names, ownership, cardinalities, transactions and failure behavior with the cited design, contracts and schema. A syntax pass is not a render, a render is not a semantic check, and none is approval. Keep failed or unchecked required checks blocking.

## 5. Reconcile changes

Apply the pre-edit impact list. Update canonical sources and affected in-scope diagrams, references, schemas, ADR proposals, contracts and handoff tasks. Link existing views. Preserve unrelated material and accepted ADRs. List stale out-of-scope items without changing them. Re-render changed views, reconcile names and relationships, summarize the semantic delta and obtain [fresh review and approval](11-architecture-validation.md) for material changes.

For example, a change from synchronous processing to messaging affects C4 relationships, producer/consumer sequences, event contracts, workflow states, duplicate handling, persistence, operating targets and failure recovery. Check each; do not assume a broker, delivery guarantee or retry policy.

Keep sources and renders local by default. Neither creating a diagram, rendering it nor approving a design authorizes [Confluence publication](confluence-publishing.md). Rendered images reach a page only through the [Diagram attachments](confluence-publishing.md#diagram-attachments) procedure.
