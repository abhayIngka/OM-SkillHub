# Data Model - {{data boundary}}

> *Instruction to be removed: Follow the Ingka data modelling levels. The conceptual model defines WHAT the data means, the logical model defines the structure regardless of technology, and the physical model defines HOW a confirmed engine stores it. If the engine and version are undecided, mark the physical model Blocked with the Q-ID. Never infer a relationship, cardinality or nullable key. Never execute DDL or migrations. Completion check: logical rules reconcile with the ER view, dictionary and contracts; the physical model is evidenced; migration, retention and recovery impacts are explicit.*

| Field | Value |
|---|---|
| Status | {{Draft, Reviewed or Stale; blocked sections}} |
| Version | {{model revision}} |
| Owner | {{data owner or responsible architect, or Unknown}} |
| Reference | {{Jira key or source ID}} |
| Sources | {{business rules, ADRs, baseline migrations, existing schema and contracts with revisions}} |
| Storage decision | {{confirmed storage model, engine, version and authority, or Unknown (Q-ID)}} |
| Related artefacts | {{logical ER diagram ID and revision, data dictionary revision, contract IDs}} |
| Assumptions | {{unverified claims and Q-IDs}} |
| Last updated | {{YYYY-MM-DD}} |
| Next action | {{first missing decision or check}} |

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

| Fact or dimension | Grain | Keys | Measures or attributes | Source |
|---|---|---|---|---|
| {{name}} | {{what one row represents}} | {{surrogate and business keys}} | {{list}} | {{logical entity}} |

## 4. Change Design

| Baseline to proposed revision | Consumer and compatibility impact | Migration order and backfill | Reconciliation and pass rule | Rollback limit and recovery | Explicit review |
|---|---|---|---|---|---|
| {{object, prior state and change}} | {{reader and writer versions, contracts and retention}} | {{prerequisites, coexistence and cutover}} | {{counts, invariants or comparison}} | {{last safe point and irreversible effects}} | {{destructive change flagged; authority and outcome, or pending}} |

## 5. Open Issues

> *Instruction to be removed: List only Q-IDs from the project register that affect this document. Do not create a second register.*

| Topic ID | Subject | Description and impact | Blocks | Resp | Status | Prio |
|---|---|---|---|---|---|---|
| {{Q-ID}} | {{short title}} | {{what is unknown and what it changes}} | {{section, check or gate}} | {{responsible for resolution, or Unknown}} | {{Open, Deferred or Answered}} | {{High, Medium or Low}} |

## 6. Contributors

| Role | Name, role and organisation |
|---|---|
| Responsible | {{data architect or engineer, or Unknown}} |
| Contributors | {{data owners and engineers consulted}} |

## 7. Revision History

| Date | Version | Description | Review and approval | Updated by |
|---|---|---|---|---|
| {{YYYY-MM-DD}} | {{revision}} | {{significant change and reason}} | {{model, ER and contract revisions compared; reviewer and findings, or pending}} | {{name or agent}} |
