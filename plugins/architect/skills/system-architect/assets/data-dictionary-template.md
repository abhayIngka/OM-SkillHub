# Data dictionary - {{domain and schema revision}}

- **Version:** {{dictionary revision}}. **Status:** {{document status}}.
- **Sources:** {{business definitions, model, contract, migration and control revisions}}.
- **Links:** {{ER and lineage diagram IDs and revisions, schema and decision register}}.

## Field definitions

Use a stable ID per meaning. Distinguish an absent field, explicit null, empty value and default. Do not derive business meaning from a column name alone.

| Field ID / entity.attribute | Business definition and owner | Logical type, unit and format | Required, nullable and default | Allowed values and invariants | Identifier / relationship | Source or question |
|---|---|---|---|---|---|---|
| {{ID and canonical name}} | {{purpose and authority}} | {{type, bounds and precision}} | {{omission and null semantics}} | {{validation and cross-field rules}} | {{key role and confirmed cardinality}} | {{section and revision or Q-ID}} |

## Lineage and handling

| Field ID | Producer and payload path | Transformation and validation | Persistence mapping | Consumers and consistency | Classification, access and retention | Verification |
|---|---|---|---|---|---|---|
| {{stable ID}} | {{operation/event version and path}} | {{conversion, loss or rejection}} | {{table.column, document path, confirmed transient use or blocked Q-ID}} | {{reader, access pattern and freshness rule}} | {{policy source, permitted roles, copies and deletion}} | {{contract and storage checks}} |

Example notation only: `F-02: event v2 field -> validated logical attribute -> storage mapping blocked by Q-004`. Do not invent a physical field to fill the row.

## Evolution

| Field ID | Baseline and proposed semantics | Affected contracts / readers | Migration, reconciliation and rollback | Approval or gap |
|---|---|---|---|---|
| {{ID}} | {{rename, type, meaning or optionality change}} | {{versions and compatibility}} | {{backfill order, test and last safe point}} | {{decision source or question}} |

- **Unresolved questions:** {{IDs and affected mappings}}.
- **Review history:** {{revision, reviewer, evidence and outstanding rechecks}}.
- **Resume:** {{next field or compatibility decision}}.

**Complete when:** Each relevant payload and persisted field has an evidenced definition, owner and lineage or a linked blocker. Names, constraints and lifecycle rules agree across contracts, ER and the applicable storage model.
