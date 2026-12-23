# Low-level design - {{component or interaction}}

- **Version:** {{design revision}}. **Status:** {{document status}}.
- **Sources:** {{HLD, significant ADRs, NFRs, contracts and exact revisions}}.
- **Early review:** {{independent Pass record and matching revisions}}.
- **Invariants:** {{what must always hold, with FR, NFR and trace IDs}}.

## View index

Link the [catalogue](diagram-catalogue-template.md) entries, not competing copies. For new views select the relevant [Mermaid patterns](mermaid-diagram-types-template.md).

| View | Source ID, revision and link | Scope and reason | Cross-check |
|---|---|---|---|
| C4 Level 3 Component | {{per significant container}} | {{operations and owner}} | {{Level 2 boundary and interfaces}} |
| Level 4 Code | {{class/interface view or justified exclusion}} | {{ambiguity the detail resolves}} | {{confirmed types and methods}} |
| Workflow / activity | {{view}} | {{trigger, guard and exception}} | {{business rule and permission}} |
| State transitions | {{view}} | {{states, terminal behavior and recovery}} | {{transaction and concurrency rules}} |

## Modules and interfaces

| Module / confirmed or proposed path | Responsibility | Input and precondition | Output or error | Dependencies and observable check |
|---|---|---|---|---|
| {{module and path status}} | {{single owner of a rule}} | {{operation, type and permissions}} | {{result, errors and side effects}} | {{contract version and test}} |

## State and transaction boundaries

| Current state | Trigger and guard | Atomic writes / commit point | Next state | Concurrent or repeated call | Recovery |
|---|---|---|---|---|---|
| {{state}} | {{actor, input and precondition}} | {{transaction scope and rollback}} | {{durable result}} | {{ordering, unique key or version rule}} | {{retry, compensate or reconcile}} |

{{Identify the source of truth and effects outside the transaction. Cite key scope, lifetime, timeouts, retryable errors, attempt limit, backoff and terminal action. Link unanswered behavior to Q-IDs.}}

## Successful flow

- **Sequence:** {{diagram ID, revision and editable source link for the normal path}}.
- **Trace:** {{trigger, actor, operation IDs, permission checks, durable commit, reply and observable result}}.
- **Verification:** {{contract check and acceptance assertion with requirement link}}.

## Partial failure and recovery

- **Sequence:** {{diagram ID, revision and editable source link for the partial-failure path}}.
- **Trace:** {{failure point, committed work, caller-visible result, retry or recovery authority and final state}}.
- **Revision impact:** {{changed messages, related states and views, evidence for revalidation and stale dependencies}}.

Example gap: `D-008 r2: the reply can be lost after commit. Q-011 blocks the retry branch until duplicate handling is confirmed.`

| Failure or invariant | Expected durable state and caller response | Signal / redaction | Operator action | Test and expected result |
|---|---|---|---|---|
| {{fault point or race}} | {{side effects that must and must not occur}} | {{correlation field, metric, threshold and sensitive exclusions}} | {{recovery and proof}} | {{repeatable assertion}} |

- **Source assumptions:** {{unverified dependency guarantees and Q-IDs}}.
- **Unresolved questions:** {{register links for missing interface, concurrency or recovery decisions}}.
- **Review history:** {{revision, reviewer, finding and recheck or pending}}.
- **Resume:** {{remaining contract or validation step}}.

**Complete when:** Both checked sequence revisions agree with the component, activity and state views and contracts, every partial effect has a recovery path and every invariant has a check.
