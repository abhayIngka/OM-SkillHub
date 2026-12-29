# Data Dictionary - {{domain and schema revision}}

> *Instruction to be removed: Ingka Business Glossary (DAtaarch 1353801042) and data contract attribute keys; rules and completion check in [09 Contracts](../references/09-api-data-contracts.md).*

> *Instruction to be removed: Copy the [document control](_common/document-control.md) block. Add **Related artefacts** (ER and lineage diagram IDs, data model and contract revisions).*

## 1. Business Terms

> *Instruction to be removed: Term status follows the Ingka Business Glossary record: Approved, Rejected, Archived or Pending Assignment. Data domain is one of the nine Level 1 Data Domains: Customer, People, Finance, Vendor, Location, Product, Fulfilment & Inventory, Technology, Sustainability. Owner and steward are the Ingka Business Owner and Ingka Business Steward. A glossary approval does not validate the technical mapping.*

| Business term | Definition | Data domain and glossary | Business owner | Business steward | Term status and source |
|---|---|---|---|---|---|
| {{term}} | {{authoritative definition}} | {{Level 1 Data Domain and glossary name}} | {{Ingka Business Owner, or ownership gap}} | {{Ingka Business Steward, or Unknown}} | {{Approved, Rejected, Archived or Pending Assignment; revision, or Q-ID}} |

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

> *Instruction to be removed: Copy the [Open Issues block](_common/open-issues.md) here in full.*

## 7. Contributors

> *Instruction to be removed: Copy the [Contributors block](_common/contributors.md) here in full.*

## 8. Revision History

> *Instruction to be removed: Copy the default variant of the [Revision History block](_common/revision-history.md) here in full.*
