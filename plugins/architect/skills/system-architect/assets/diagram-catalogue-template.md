# Diagram catalogue - {{project and scope}}

- **Version:** {{catalogue revision}}. **Status:** {{document status}}.
- **Sources:** {{approved and working design revisions, standards, question register and trace location}}.
- **MCP capabilities:** {{permitted endpoint and classification basis, actual operations and input schema, supported types and export formats, privacy limits or unavailable}}.

## View inventory

Follow the [Mermaid lifecycle](../references/mermaid-lifecycle.md). Use one entry per view and revision; link it from each applicable stage. Record exclusions and blocked requests even when no source exists.

| Stage | Diagram ID and title | Scope and type | As-is / to-be / option | Action and reason | Canonical source location | Revision and status | Requirement / NFR links | ADR and question links |
|---|---|---|---|---|---|---|---|---|
| {{stage IDs}} | {{stable ID and descriptive title}} | {{boundary, C4 level or journey; identify fallback}} | {{one designation}} | {{Create, Update, Reuse, Blocked or Not applicable; cite basis}} | {{one .mmd or document and block anchor, or reason absent}} | {{working revision and state}} | {{linked IDs}} | {{decision and Q-IDs}} |

## Verification evidence

Use separate results with evidence: passed, failed or not checked. Record the exact input revision for each operation. A render cannot establish visual or semantic correctness.

| Diagram ID and revision | Syntax | Rendering | Visual readability | Architectural meaning | Available render / export | Outstanding action |
|---|---|---|---|---|---|---|
| {{ID and exact revision}} | {{MCP result}} | {{MCP result}} | {{inspection, labels and layout}} | {{reviewer, sources and reconciled relationships}} | {{local or approved private reference and format, or none}} | {{blocked check and reason}} |

Example only: `D-003 r2: Update; Draft - MCP verification pending. Syntax and rendering not checked: endpoint unavailable. Readability not checked. Meaning compared with AC-2. No current render.`

## Change and review history

| ID | Previous / current revision | Trigger and semantic change | Affected elements, contracts and schemas | Stale references | Review and approval evidence |
|---|---|---|---|---|---|
| {{ID}} | {{revisions}} | {{what changed and why}} | {{linked IDs}} | {{out-of-scope items}} | {{reviewed revision and separate approval, or pending}} |

- **Unresolved questions:** {{register IDs and affected views}}.
- **Resume:** {{first unsupported view or check and evidence needed}}.

**Complete when:** Each required view has a reasoned action, every existing view has one editable source, and exact-revision checks, pending work and approval state are distinguishable.
