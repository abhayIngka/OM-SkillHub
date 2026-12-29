# Data Model - {{data boundary}}

> *Instruction to be removed: Ingka data modelling levels (DAtaarch 533620913); rules and completion check in [09 Contracts](../references/09-api-data-contracts.md).*

> *Instruction to be removed: Copy the [document control](_common/document-control.md) block. Add **Storage decision** (storage model, engine, version and authority, or Unknown (Q-ID)) and **Related artefacts** (ER diagram ID and revision, dictionary revision, contract IDs).*

## 1. Conceptual Data Model

| Data concept | Definition | Data domain | Business owner | Source |
|---|---|---|---|---|
| {{concept}} | {{business meaning}} | {{Ingka data domain}} | {{owner, or Unknown}} | {{section and revision, or Q-ID}} |

## 2. Logical Data Model

### 2.1 Entities

| Entity ID and name | Definition | Business identifier | Ownership and allowed writers | Invariants | Evidence |
|---|---|---|---|---|---|
| {{E-01: name}} | {{meaning}} | {{how instances are distinguished}} | {{source of truth and authority}} | {{rules that always hold}} | {{revision or Q-ID}} |

### 2.2 Relationships

| Relationship and roles | Cardinality and optionality (each end) | Identifying or independent; deletion behaviour | Consistency rule | ER element and source |
|---|---|---|---|---|
| {{confirmed association}} | {{minimum and maximum in each direction}} | {{lifecycle dependency}} | {{transaction or reconciliation rule}} | {{diagram revision and evidence}} |

## 3. Physical Data Model

### 3.1 Relational

| Schema and table | Column / dictionary ID | Type, length, precision and scale | Nullability and default | Primary / foreign key | Uniqueness, checks and referential actions |
|---|---|---|---|---|---|
| {{qualified name}} | {{field mapping}} | {{exact supported type}} | {{explicit rule}} | {{ordered columns and target}} | {{constraints, ON UPDATE and ON DELETE}} |

| Access pattern and evidence | Index or partition key | Expected benefit | Write and storage cost; verification |
|---|---|---|---|
| {{query, filter, sort, volume and frequency}} | {{columns and order, or justified omission}} | {{operation improved}} | {{trade-off and planned check}} |

- **Review-only DDL:** {{dialect-specific statements in a fenced SQL block or the reviewed source reference, with engine and version, dependencies and destructive operations flagged; omit while required choices are unresolved}}.

### 3.2 Non-Relational

| Collection or record shape | Key and partition design | Validation and invariants | Access patterns and consistency | Lifecycle and ownership |
|---|---|---|---|---|
| {{logical mapping and version}} | {{identity, distribution and ordering}} | {{required fields, bounds and atomic scope}} | {{reads, writes and conflict resolution}} | {{retention, expiry, deletion and owner}} |

### 3.3 Dimensional (Analytical Use Only)

> *Instruction to be removed: Dimensional model (Ingka Data Modeling Guidelines): Not applicable unless there is an analytical use case.*

| Fact or dimension | Grain | Keys | Measures or attributes | Source |
|---|---|---|---|---|
| {{name}} | {{what one row represents}} | {{surrogate and business keys}} | {{list}} | {{logical entity}} |

## 4. Change Design

| Baseline to proposed revision | Consumer and compatibility impact | Migration order and backfill | Reconciliation and pass rule | Rollback limit and recovery | Explicit review |
|---|---|---|---|---|---|
| {{object, prior state and change}} | {{reader and writer versions, contracts and retention}} | {{prerequisites, coexistence and cutover}} | {{counts, invariants or comparison}} | {{last safe point and irreversible effects}} | {{destructive change flagged; authority and outcome, or pending}} |

## 5. Open Issues

> *Instruction to be removed: Copy the [Open Issues block](_common/open-issues.md) here in full.*

## 6. Contributors

> *Instruction to be removed: Copy the [Contributors block](_common/contributors.md) here in full.*

## 7. Revision History

> *Instruction to be removed: Copy the default variant of the [Revision History block](_common/revision-history.md) here in full.*
