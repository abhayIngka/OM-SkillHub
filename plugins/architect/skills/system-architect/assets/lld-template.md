# Low Level Design - {{component or interaction}}

> *Instruction to be removed: Follow the Ingka Low Level Design structure. The LLD stores technology-specific detail for technical people working hands-on with the system and always refers to the HLD. Store secrets in vaults and record only their reference. Start only after the early independent review passes. Completion check: success and partial-failure sequences agree with the component, activity and state views and the contracts, every partial effect has a recovery path and every invariant has a check.*

| Field | Value |
|---|---|
| Status | {{Draft, Reviewed or Stale}} |
| Version | {{design revision}} |
| Owner | {{responsible engineer or architect, or Unknown}} |
| Reference to High Level Design | {{HLD title and exact revision}} |
| Sources | {{significant ADRs, NFRs, contracts and exact revisions}} |
| Early review | {{independent pass record and matching revisions, or pending}} |
| Publication date | {{YYYY-MM-DD, or not published}} |
| Assumptions | {{unverified dependency guarantees and Q-IDs}} |
| Last updated | {{YYYY-MM-DD}} |
| Next action | {{remaining contract or validation step}} |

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

{{Runtime, environments, network and scaling configuration, with HLD deployment reference.}}

## 5. Data

{{Store configuration, schema and migration references.}}

## 6. Development

{{Local setup, test isolation from production data and promotion of changes between environments.}}

## 7. Operation

{{Monitoring, alerting, support handling, incident recovery and data-quality checks.}}

## 8. Security

{{Application-to-application and user authentication and authorisation, and protected configuration references. Never include secret values.}}

## 9. References

| # | Item | Description | Reference and revision | Remark |
|---|---|---|---|---|
| {{1}} | {{document, repository path or configuration}} | {{what it covers}} | {{ID, path and revision}} | {{note}} |

## 10. Open Issues

> *Instruction to be removed: List only Q-IDs from the project register that affect this document. Do not create a second register.*

| Topic ID | Subject | Description and impact | Blocks | Resp | Status | Prio |
|---|---|---|---|---|---|---|
| {{Q-ID}} | {{short title}} | {{what is unknown and what it changes}} | {{section, check or gate}} | {{responsible for resolution, or Unknown}} | {{Open, Deferred or Answered}} | {{High, Medium or Low}} |

## 11. Contributors

| Role | Name, role and organisation |
|---|---|
| Responsible | {{engineer or architect, or Unknown}} |
| Contributors | {{engineers and specialists consulted}} |

## 12. Revision History

| Date | Version | Description | Review and approval | Updated by |
|---|---|---|---|---|
| {{YYYY-MM-DD}} | {{revision}} | {{significant change; changed messages, states and views; stale dependencies}} | {{reviewer, finding and recheck, or pending}} | {{name or agent}} |
