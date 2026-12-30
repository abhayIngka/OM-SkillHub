# Low Level Design - {{component or interaction}}

> *Instruction to be removed: Ingka Low Level Design (IIARCH 942588388); rules and completion check in [08 Detailed design](../references/08-detailed-design.md).*

> *Instruction to be removed: Copy the [document control](_common/document-control.md) block. Rename Reference to **Reference to High Level Design** (HLD title and exact revision); Status follows the [LLD publishing status](../references/confluence-publishing.md#ingka-page-conventions), for example `Work in Progress (Reviewed)`. Add **Early review** (independent pass record and revisions, or pending) and **Publication date** (YYYY-MM-DD, or not published).*

## 1. Introduction

| Invariant | FR / NFR and trace row | Check |
|---|---|---|
| {{what must always hold}} | {{IDs}} | {{repeatable assertion}} |

## 2. Component Design

### 2.1 Views

| View | Diagram ID and revision | Scope and reason | Cross-check |
|---|---|---|---|
| C4 Component | {{per significant container}} | {{operations and owner}} | {{container boundary and interfaces}} |
| Code | {{class or interface view, or justified exclusion}} | {{ambiguity the detail resolves}} | {{confirmed types and methods}} |
| Workflow / activity | {{view}} | {{trigger, guard and exception}} | {{business rule and permission}} |
| State transitions | {{view}} | {{states, terminal behaviour and recovery}} | {{transaction and concurrency rules}} |

### 2.2 Modules and Interfaces

| Module and path | Responsibility | Input and precondition | Output or error | Dependencies and check |
|---|---|---|---|---|
| {{module; confirmed or Proposed path}} | {{single owner of a rule}} | {{operation, type and permissions}} | {{result, errors and side effects}} | {{contract version and test}} |

## 3. Behaviour

### 3.1 State and Transaction Boundaries

| Current state | Trigger and guard | Atomic writes / commit point | Next state | Concurrent or repeated call | Recovery |
|---|---|---|---|---|---|
| {{state}} | {{actor, input and precondition}} | {{transaction scope and rollback}} | {{durable result}} | {{ordering, unique key or version rule}} | {{retry, compensate or reconcile}} |

- **Source of truth and external effects:** {{effects outside the transaction; key scope, lifetime, timeouts, retryable errors, attempt limit, backoff and terminal action, or Q-IDs}}.

### 3.2 Normal Flow

- **Sequence:** {{diagram ID and revision}}.
- **Trace:** {{trigger, actor, operation IDs, permission checks, durable commit, reply and observable result}}.
- **Verification:** {{contract check and acceptance assertion with requirement ID}}.

### 3.3 Partial Failure and Recovery

- **Sequence:** {{diagram ID and revision}}.
- **Trace:** {{failure point, committed work, caller-visible result, recovery authority and final state}}.

| Failure or invariant | Expected durable state and caller response | Signal / redaction | Operator action | Test and expected result |
|---|---|---|---|---|
| {{fault point or race}} | {{side effects that must and must not occur}} | {{correlation field, metric, threshold and excluded sensitive data}} | {{recovery and proof}} | {{repeatable assertion}} |

## 4. Infrastructure

> *Instruction to be removed: Sections 4-8 answer the IIARCH perspective questions, one row per question; cite the HLD view or evidence, or write Unknown (Q-ID).*

| Aspect | Design and configuration | HLD reference or evidence |
|---|---|---|
| Geography: where the system operates | {{regions and zones}} | {{HLD deployment view ID, or Q-ID}} |
| Network: firewalls and caching | | |
| Resources and environments | | |
| Size and scaling | | |
| Infrastructure as code location | | |

## 5. Data

| Entity | Owner | Operated on by (on behalf of) | Storage | Retention | PII class | Backup and restore | Audit proof |
|---|---|---|---|---|---|---|---|
| {{entity and schema version}} | {{owning system or team}} | {{systems and users}} | {{store and location}} | {{period and basis}} | {{class, or none}} | {{RPO, RTO and restore test}} | {{how responsible handling is shown to auditors}} |

## 6. Development

| Aspect | Design and configuration | Evidence |
|---|---|---|
| Repository or module | {{confirmed or Proposed path}} | {{source}} |
| Isolation from production data | | |
| Promotion between environments | | |
| Build | | |
| Test strategy | | |
| Feature flags | | |

## 7. Operation

| Aspect | Design and configuration | Evidence |
|---|---|---|
| Incident recovery | {{runbook and recovery steps}} | {{source}} |
| User-request support | | |
| Detection of service degradation | | |
| Detection of data-quality degradation | | |
| Alerts and on-call | | |
| Deployment strategy and rollback | | |

## 8. Security

| Aspect | Design and configuration | Evidence |
|---|---|---|
| Application-to-application access | {{identity and permission}} | {{source}} |
| User authentication and authorisation | | |
| Static and dynamic protection | | |
| Secrets | {{vault reference per secret; never the value}} | |

## 9. References

| # | Item | Description | Link | Remark |
|---|---|---|---|---|
| {{1}} | {{document, repository path or configuration}} | {{what it covers}} | {{plain-text ID, path and revision}} | {{note}} |

## 10. Open Issues

> *Instruction to be removed: Copy the [Open Issues block](_common/open-issues.md) here in full.*

## 11. Contributors

> *Instruction to be removed: Copy the [Contributors block](_common/contributors.md) here in full.*

## 12. Revision History

> *Instruction to be removed: Copy the default variant of the [Revision History block](_common/revision-history.md) here in full.*
