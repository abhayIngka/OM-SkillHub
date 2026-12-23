# Current state - {{journey and system}}

- **Version:** {{map revision}}. **Status:** {{document status}}.
- **Sources:** {{repository revision, relevant documents, environment and access limits}}.
- **Scope:** {{trigger through outcome, requirement IDs and trace rows}}.
- **Context:** {{greenfield, extension, replacement, migration or Unknown with Q-ID and basis}}.
- **Environment:** {{confirmed repositories, versions, deployed scope and compatibility obligations}}.

## As-is views

Link the project catalogue for C4 context and containers, deployment, integration flows, critical sequence and existing ER view. Include the schema and migration baseline when applicable. Do not draw proposed elements as current ones.

| View ID and revision | Catalogue action and reason | Observed source and revision | Difference from approved future state | Gap |
|---|---|---|---|---|
| {{view or required scope}} | {{link to entry}} | {{path, environment and proof}} | {{decision and affected element}} | {{Q-ID and blocked change}} |

## Observed path

Use one row per hop from entry through services, storage, integrations and response. For a greenfield boundary, replace nonexistent internal hops with the integration context below.

| Order | Caller to receiver | Input and effect | Data / transaction boundary | Failure behavior | Evidence | Test and assertion |
|---|---|---|---|---|---|---|
| {{n}} | {{route or event to handler}} | {{validated input and result}} | {{read/write and authority}} | {{propagation or retry}} | {{path:symbol or document section}} | {{test path and what it checks, not assumed pass}} |

Example format: `2. Hold handler -> store; create one active hold; concurrent request refused; cite the write constraint and its concurrency test.`

## Dependencies and gaps

| System or dataset | Producer / consumer | Owner and trust boundary | Dependency or constraint | Observed vs required | Action and evidence needed |
|---|---|---|---|---|---|
| {{external service or store}} | {{direction and protocol}} | {{confirmed owner or Unknown}} | {{version, quota or coupling}} | {{gap and IDs}} | {{reuse, change or confirm}} |

- **Greenfield context:** {{confirmed absences, expected interfaces and supplied platform constraints; separate inaccessible evidence}}.
- **Decision conflicts:** {{accepted ADR, contrary evidence, affected path and authority required}}.
- **Schema reconciliation:** {{ER relationship vs current keys, uniqueness and nullability; cite both revisions and Q-ID before changing either}}.
- **Source assumptions:** {{unverified dependency claims and Q-IDs}}.
- **Unresolved questions:** {{register links for missing evidence, ownership or compatibility and what each blocks}}.
- **Review history:** {{revision, reviewer and corrections or pending}}.
- **Resume:** {{next hop or integration to confirm}}.

**Complete when:** A reader can retrace the journey, compare each view with its evidence, or distinguish confirmed greenfield absences from inaccessible sources.
