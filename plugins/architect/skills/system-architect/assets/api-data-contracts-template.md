# API and Data Contract - {{interface name and version}}

> *Instruction to be removed: One exchange boundary. Web and Event APIs: sections 1-5 and 8-12; Data Access APIs (data products) also sections 6-7 and the Ingka data contract YAML (DAtaarch 718806092). Rules and completion check in [09 Contracts](../references/09-api-data-contracts.md).*

> *Instruction to be removed: Copy the [document control](_common/document-control.md) block; Version holds the document version and the wire or schema version. Add **Approved date** (date and authority, or pending) and **Reviewed by** (reviewer, or pending).*

## 1. Background and Usage

- **Purpose:** {{why this exchange exists and the use it supports}}.
- **Producer and consumers:** {{who sends, receives and owns the authoritative data}}.
- **Related views and models:** {{integration sequence, data lineage and logical ER diagram IDs; database schema and data dictionary revisions; confirmed transient data}}.

## 2. Integration

> *Instruction to be removed: API style is Web API, Event API or Data Access API. Integration pattern is Request-Reply, Data Replication, Messaging, Pub-Sub or Other.*

| API name | API style | API provider system | API consumer system | Integration pattern | API tech | Status |
|---|---|---|---|---|---|---|
| {{name and version}} | {{style}} | {{SMC name}} | {{SMC name}} | {{pattern}} | {{for example REST, GraphQL, AsyncAPI on a broker, SQL on a warehouse}} | {{prospect, dev or prod}} |

- **Delivery guarantees:** {{ordering, at-least-once or exactly-once semantics, idempotency scope and replay window, or Q-ID}}.
- **Authorisation:** {{principal, permissions, resource scope, field restrictions and denial behaviour}}.

## 3. Schema

> *Instruction to be removed: Replace the skeleton with the actual schema, including referenced types, constraints, required and nullable fields, defaults and errors. A field list is not a contract.*

```yaml
openapi: 3.1.0
info: {title: "{{API name}}", version: "{{version}}"}
paths:
  "{{/resource}}":
    "{{method}}":
      operationId: "{{operationId}}"
      security: ["{{scheme}}"]
      requestBody: {}   # {{schema with required fields and bounds}}
      responses: {}     # {{success and every documented error}}
components:
  schemas: {}           # {{shared types}}
```

## 4. Behaviour and Examples

| Input or condition | Expected output and durable effect | Consumer action |
|---|---|---|
| {{valid request}} | {{response and single durable effect}} | {{what the consumer does}} |
| {{repeat after a lost reply}} | {{same result; no duplicate effect}} | {{treat as success}} |
| {{invalid input}} | {{error code; no write}} | {{correct input}} |
| {{missing or insufficient authorisation}} | {{error code; no write}} | {{obtain access or stop}} |
| {{conflict}} | {{error code; no write}} | {{resolve; no automatic retry}} |
| {{temporary failure}} | {{error code; outcome uncertain}} | {{retry within the agreed budget}} |

## 5. Service Level

| Item | Value and basis |
|---|---|
| Type | {{SLO or SLA}} |
| General availability / end of support / end of life | {{dates, or Unknown}} |
| Frequency and latency | {{update frequency and data latency with units}} |
| Availability | {{period and driver}} |
| Retention | {{period, unit and driver: business, regulatory, security or technical}} |

## 6. Data Contract Information

> *Instruction to be removed: Data products only. Keys follow the Ingka data contract. Confidentiality, integrity and availability use the Ingka classification scale.*

| Key | Value |
|---|---|
| guid / version / templateVersion | {{identifier, contract version and template version}} |
| dataProductID / dataProductName | {{data product}} |
| contractType / contractStatus | {{agreement type; Active, Suspended or Deprecated}} |
| interfaceName / interfaceType / interfaceServiceType | {{output port, Data Access API, service}} |
| usageConsumptionMode / usageDescription / limitationsDescription | {{Analytical or Operational; purpose; limits}} |
| contact | {{contact type, channel type and address}} |
| dataClassification | {{confidentiality, integrity, availability, containsPersonalData, containsSensitivePersonalData}} |

```yaml
version: "{{contract version}}"
templateVersion: "{{major.minor}}"
dataProductID: "{{ID}}"
interfaceType: "{{Data Access API}}"
serviceLevel: {}        # {{type, generalAvailable, frequency, latency, retention}}
dataset:
  - object:
      - objectName: "{{qualified physical name}}"
        objectType: "{{TABLE, VIEW or other}}"
        logicalName: "{{logical name}}"
        attributes: []  # {{attributeName, isPrimaryKey, physicalType, isNullable per attribute}}
quality: []             # {{ruleId, description, dimension, attribute}}
accessRequest: []       # {{channelType, channelAddress}}
roles: []               # {{role, access, approvers}}
```

## 7. Quality, Security and Access

| Rule ID | Description | Dimension | Attribute | Severity and business impact | Schedule |
|---|---|---|---|---|---|
| {{ID}} | {{check}} | {{completeness, validity or other}} | {{qualified attribute}} | {{error or warning; impact}} | {{frequency}} |

| Role | Access | Approvers | Request channel |
|---|---|---|---|
| {{Consumer or other}} | {{read only or other}} | {{first and second level}} | {{channel}} |

## 8. Data Lifecycle and Lineage

| Payload path | Dictionary ID and transformation | Logical entity / invariant | Physical mapping or transient use | Source of truth and writers | Sensitivity, retention and deletion |
|---|---|---|---|---|---|
| {{versioned field}} | {{type, format and validation}} | {{business identifier and relationship}} | {{schema version, collection or Q-ID}} | {{owner and update rule}} | {{classification, copies and purge method}} |

## 9. Compatibility and Change

| Old / new producer and consumer | Compatibility and breaking change | Migration and backfill | Rollback or recovery | Contract test and expected result |
|---|---|---|---|---|
| {{versions and direction}} | {{reader behaviour}} | {{order, validation and deprecation condition}} | {{last safe point}} | {{trace ID and assertion}} |

- **Verification:** {{schema validation, examples, consumer and persistence checks; actual results or Not run}}.

## 10. Open Issues

> *Instruction to be removed: Copy the [Open Issues block](_common/open-issues.md) here in full.*

## 11. Contributors

> *Instruction to be removed: Copy the [Contributors block](_common/contributors.md) here in full.*

## 12. Change History

> *Instruction to be removed: Copy the data contract variant of the [Revision History block](_common/revision-history.md) here in full.*
