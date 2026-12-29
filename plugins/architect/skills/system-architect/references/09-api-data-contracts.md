# 09. API and data contracts

- **Purpose:** Define the exchange, the meaning of its data and how that data is stored and changed.
- **Required inputs:** Requested interface or data boundary, business rules, participants, persistence decisions and existing versions where applicable.
- **Prerequisites:** Inspect relevant [design interfaces](08-detailed-design.md), policies and consumer evidence. For a contract, ER, schema or dictionary request, enter here directly. Do not generate unrelated documents.
- **Output:** As scoped, [versioned API or event contract](../assets/api-data-contracts-template.md), [database schema](../assets/database-schema-template.md) and [data dictionary](../assets/data-dictionary-template.md). Link them by revision.

## Evidence to inspect

Use [discovery](discovery.md) on contracts and fixtures, approved data definitions, ownership and retention rules, ER sources, schema snapshots, migration history, actual access patterns, engine/version decisions and producer/consumer tests. Compare baseline and proposed revisions separately.

## Open questions to ask when unanswered

- Who produces, consumes, owns and may change each contract or dataset?
- Which fields, types, identifiers, keys, invariants and relationships are confirmed? What are the minimum and maximum cardinalities at each end?
- Which access patterns, consistency, versioning, retention and migration constraints apply?
- Which storage model, engine and version are approved? Which changes require explicit review?

## Actions

1. Identify producer, consumers, data owner, source of truth, transport, version and authorization per operation. Document resource scope, permissions and denied behavior.
2. Supply the actual applicable machine-readable schema: OpenAPI for HTTP, AsyncAPI for messaging or an appropriate typed data schema. Include required fields, types, bounds, formats, nullability, defaults and constraints. Resolve references. Do not invent missing fields to make a schema appear complete.
3. Provide valid and invalid examples with expected responses, error codes and retryability. Record confirmed idempotency scope and lifetime, duplicate and conflict behavior, timeouts, ordering, pagination or delivery semantics.
4. Map payload fields through the dictionary to logical attributes, transformations, persistence or confirmed transient use. Identify owners, allowed writers, consistency, retention and deletion across copies.
5. Compare baseline and proposed readers, writers and models. Describe compatibility, versioning, deprecation, migration ordering, backfill, reconciliation, rollback limits and consumer impacts. Flag destructive or irreversible changes for explicit review. Never execute DDL or migrations.

## Diagrams and schemas to create or update

Record [view actions](mermaid-lifecycle.md) for integration sequences, data lineage and the logical ER diagram. Link each to the corresponding API/event schema, dictionary and applicable storage model.

| Model | Required detail | Decision boundary |
|---|---|---|
| Conceptual / logical | Business definitions, ownership, identifiers, relationships, cardinality, optionality and invariants | Omit unconfirmed edges and ask. An ER diagram is not a physical schema. |
| Physical relational | Schemas, tables, columns, types, lengths/precision, nullability, defaults, primary and foreign keys, uniqueness, checks, indexes and referential actions | Require confirmed engine and version. Justify indexes and partitioning against known access patterns. Provide reviewable dialect-specific DDL only when in scope and supported. |
| Non-relational | Collections, documents, keys, partition design, validation, access patterns, consistency and lifecycle | Use only for a selected model. Do not impose relational storage rules. |

## Validation

Check examples against the schema and both sides of the contract. Reconcile payload types and optionality with the dictionary, ER, key constraints and ownership. Verify compatibility, backfill checks and rollback behavior on paper. Use available local schema validators when permitted; distinguish manual checks from executed validation. Trace acceptance and negative tests.

**Decisions:** Record confirmed representation, compatibility guarantees and access rights. Surface breaking changes and open choices for decision.

**Evidence:** Link source revisions, prior schemas, constraint sources and verification results or [gaps](definitions.md).

## Exit criteria

Participants can predict successful, invalid, unauthorized and repeated exchanges. In-scope schemas, examples, lineage and evolution rules agree. A confirmed logical model may stand alone; do not imply physical readiness.

**Template rules and completion checks.** *Contract:* provide OpenAPI for Web APIs, AsyncAPI for Event APIs and the Ingka data contract YAML for Data Access APIs, and never adopt example values; the schema resolves, examples and errors match it, lineage agrees with the data model, repeated operations have defined outcomes and both sides can check compatibility and migration. *Data model:* the conceptual model defines what the data means, the logical model its structure regardless of technology and the physical model how a confirmed engine stores it; never infer a relationship, cardinality or nullable key; logical rules reconcile with the ER view, dictionary and contracts, the physical model is evidenced and migration, retention and recovery impacts are explicit. *Dictionary:* define each field once with the Ingka data contract attribute keys and glossary roles, distinguish an absent field, an explicit null, an empty value and a default, and never derive business meaning from a column name; each relevant field has an evidenced definition, owner and lineage or a linked blocker, and names, constraints and lifecycle rules agree across contracts, ER and storage.

**Blocked path:** For a schema/ER conflict cite both revisions and ask which governs before changing the relationship. With an undecided engine or version, deliver only confirmed logical details and mark physical design and engine-specific DDL Blocked. For other gaps hold the affected section and link its Q-ID.

**Next:** Stop for focused work. In a full workflow, [assess controls](10-security-compliance-review.md).

For any page or child page use [Confluence publishing](confluence-publishing.md).
