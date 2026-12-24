# Data Dictionary - {{domain and schema revision}}

> *Instruction to be removed: Define each field once, using the Ingka data contract attribute keys and business glossary roles. Data domains are Customer, People, Finance, Vendor, Location, Product, Fulfilment & Inventory, Technology and Sustainability. Distinguish an absent field, an explicit null, an empty value and a default. Do not derive business meaning from a column name. Completion check: each relevant payload and persisted field has an evidenced definition, owner and lineage or a linked blocker, and names, constraints and lifecycle rules agree across contracts, ER and storage.*

| Field | Value |
|---|---|
| Status | {{Draft, Reviewed or Stale}} |
| Version | {{dictionary revision}} |
| Owner | {{data owner or steward, or Unknown}} |
| Reference | {{Jira key or source ID}} |
| Sources | {{business definitions, data model, contracts, migrations and controls with revisions}} |
| Related artefacts | {{ER and lineage diagram IDs, data model and contract revisions}} |
| Assumptions | {{unverified claims and Q-IDs}} |
| Last updated | {{YYYY-MM-DD}} |
| Next action | {{next field or compatibility decision}} |

## 1. Business Terms

> *Instruction to be removed: Term status follows the glossary record. A glossary approval does not validate the technical mapping.*

| Business term | Definition | Data domain and glossary | Business owner | Business steward | Term status and source |
|---|---|---|---|---|---|
| {{term}} | {{authoritative definition}} | {{domain and glossary name}} | {{owner, or ownership gap}} | {{steward, or Unknown}} | {{status, revision, or Q-ID}} |

## 2. Attribute Definitions

| Field ID | Attribute name | Logical name and business term | Logical / physical type | Primary key | Nullable, default and absent meaning | Allowed values and validation | Critical data element |
|---|---|---|---|---|---|---|---|
| {{F-01}} | {{qualified physical name}} | {{logical name; term}} | {{type, unit, format and bounds}} | {{true or false}} | {{omission and null semantics}} | {{rules and cross-field invariants}} | {{true or false}} |

## 3. Classification and Protection

| Field ID | Confidentiality | Integrity | Availability | Personal data | Sensitive personal data | Protection method | Retention and deletion |
|---|---|---|---|---|---|---|---|
| {{ID}} | {{rating and source}} | {{rating}} | {{rating}} | {{true or false}} | {{true or false}} | {{encryption, masking or none}} | {{period, authority and purge method}} |

## 4. Lineage and Transformation

| Field ID | Source (producer and payload path) | Transformation logic | Persistence mapping | Consumers and consistency | Verification |
|---|---|---|---|---|---|
| {{ID}} | {{operation or event version and path}} | {{conversion, loss or rejection}} | {{table.column, document path, transient use or Q-ID}} | {{reader, access pattern and freshness}} | {{contract and storage checks}} |

## 5. Evolution

| Field ID | Baseline and proposed semantics | Affected contracts / readers | Migration, reconciliation and rollback | Approval or gap |
|---|---|---|---|---|
| {{ID}} | {{rename, type, meaning or optionality change}} | {{versions and compatibility}} | {{backfill order, test and last safe point}} | {{decision source, or Q-ID}} |

## 6. Open Issues

> *Instruction to be removed: List only Q-IDs from the project register that affect this document. Do not create a second register.*

| Topic ID | Subject | Description and impact | Blocks | Resp | Status | Prio |
|---|---|---|---|---|---|---|
| {{Q-ID}} | {{short title}} | {{what is unknown and what it changes}} | {{section, check or gate}} | {{responsible for resolution, or Unknown}} | {{Open, Deferred or Answered}} | {{High, Medium or Low}} |

## 7. Contributors

| Role | Name, role and organisation |
|---|---|
| Responsible | {{data architect or steward, or Unknown}} |
| Contributors | {{data owners and engineers consulted}} |

## 8. Revision History

| Date | Version | Description | Review and approval | Updated by |
|---|---|---|---|---|
| {{YYYY-MM-DD}} | {{revision}} | {{significant change and reason}} | {{reviewer, evidence and outstanding rechecks, or pending}} | {{name or agent}} |
