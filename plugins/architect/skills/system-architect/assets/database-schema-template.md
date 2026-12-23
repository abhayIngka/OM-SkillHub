# Database design - {{data boundary}}

- **Version:** {{model revision}}. **Status:** {{document status and blocked sections}}.
- **Sources:** {{business rules, ADRs, baseline migrations, existing schema, contracts and exact revisions}}.
- **Links:** {{logical ER diagram ID and revision, data dictionary, trace rows and question register}}.
- **Decision:** {{confirmed storage model, engine, version and authority, or Unknown with Q-ID}}.

## Conceptual and logical model

Document what the data means independently of how it is stored. Link the ER view; it is not a physical schema.

| Entity ID and definition | Ownership and allowed writers | Business identifier | Invariants | Evidence / question |
|---|---|---|---|---|
| {{entity and meaning}} | {{source of truth and authority}} | {{how instances are distinguished}} | {{rules that always hold}} | {{revision or Q-ID}} |

| Relationship and roles | Cardinality and optionality at each end | Identity and lifecycle dependency | Consistency rule | ER element and source |
|---|---|---|---|---|
| {{confirmed association}} | {{minimum and maximum in each direction}} | {{independent or identifying, deletion behavior}} | {{transaction or reconciliation rule}} | {{diagram revision and evidence}} |

Example gap: `Q-007: Is the association optional?` Keep the confirmed entities. Do not draw a guessed edge or infer a nullable foreign key.

## Physical relational model

Use only for a confirmed relational engine and version. If undecided, mark physical design and DDL **Blocked** with the question ID. If a different model is confirmed, cite that decision and use the appropriate section below.

| Schema and table | Column / dictionary ID | Dialect type, length, precision and scale | Nullability and default | Primary / foreign key and referenced columns | Uniqueness, checks and referential actions |
|---|---|---|---|---|---|
| {{qualified name}} | {{field mapping}} | {{exact supported type and bounds}} | {{explicit rule}} | {{ordered columns and target}} | {{constraints, ON UPDATE and ON DELETE}} |

| Known access pattern and evidence | Index or partition key and order | Expected benefit | Write / storage cost and verification |
|---|---|---|---|
| {{query, filter, sort, volume and frequency}} | {{columns, strategy or justified omission}} | {{specific operation improved}} | {{trade-off and planned check}} |

**Review-only DDL:** {{when in scope, supply the actual dialect-specific statements in a fenced SQL block or link the exact reviewed source; identify engine/version, dependencies and destructive operations}}. Never execute DDL or migrations. Do not emit dialect-specific statements while required choices are unresolved.

## Non-relational model

Use the selected store's own concepts. Do not force tables or foreign keys onto it.

| Collection / document or record shape | Key and partition design | Validation and invariants | Access patterns and consistency | Lifecycle and ownership |
|---|---|---|---|---|
| {{logical mapping and version}} | {{identity, distribution and ordering}} | {{required fields, bounds and atomic scope}} | {{reads, writes, conflict resolution and evidence}} | {{retention, expiration, deletion and owner}} |

## Change design

| Baseline to proposed revision | Impact on consumers and compatibility | Migration order and backfill | Reconciliation and pass rule | Rollback limit and recovery | Explicit review |
|---|---|---|---|---|---|
| {{object, prior state and delta}} | {{reader/writer versions, contracts and retention}} | {{prerequisites, coexistence and cutover}} | {{counts, invariants or comparison and evidence}} | {{last safe point and irreversible effects}} | {{flag destructive changes; authority, outcome or pending}} |

- **Unresolved questions:** {{IDs, blocked elements and safe independent work}}.
- **Review history:** {{model, ER and contract revisions compared, reviewer and findings}}.
- **Resume:** {{first missing decision or check}}.

**Complete when:** Logical rules reconcile with the ER view, dictionary and contracts; the applicable physical model is evidenced; migration, data retention and recovery impacts are explicit. Unresolved or irreversible changes cannot silently pass review.
