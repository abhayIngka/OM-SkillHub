# Implementation plan - {{approved capability}}

- **Version:** {{plan revision}}. **Status:** {{document status; not execution progress}}.
- **Sources:** {{approved design set, requirement links, ADRs, contracts and exact revisions}}.
- **Gate evidence:** {{early and integrated Pass records, required diagram and schema checks, independent rechecks, register free of blocking questions and explicit user approval of this design revision}}.
- **Goal and exclusions:** {{observable result and scope limits}}.
- **Shared constraints:** {{exact quality limits, compatibility guarantees and invariants applying to all tasks}}.

## Dependency order

| Task ID | Independently verifiable outcome | Requires | Produces for later tasks | Requirement and ADR links | View and schema basis |
|---|---|---|---|---|---|
| {{stable ID}} | {{one testable change}} | {{earlier task IDs and external prerequisites}} | {{interface or verified capability}} | {{FR / NFR and decision revisions}} | {{approved diagram, contract and schema IDs and revisions}} |

## Task {{ID}} - {{specific outcome}}

Repeat this block in dependency order. Split a task if its outcomes can be verified independently.

- **Basis:** {{trace row, requirement, AC, ADR, diagram element, contract and dictionary links as applicable}}.
- **Depends on:** {{task IDs, inputs and observable preconditions}}.
- **Affected modules:** {{responsibility, confirmed source and test paths, or Proposed locations}}.
- **Expected behavior:** {{inputs, output, state change and failure behavior}}.
- **Interfaces:** {{exact operation, schema version, constraints and consumer expectation}}.

| Step for Engineering | Check or action | Expected result |
|---|---|---|
| 1. Establish the gap | {{specific acceptance or contract test and fixture}} | {{failure expected before the change and why}} |
| 2. Deliver the behavior | {{smallest change to the named boundary}} | {{observable new behavior and unchanged invariant}} |
| 3. Verify | {{confirmed command or precise test procedure; include a negative case}} | {{pass criteria, exact response, side effects and regression check}} |

Example only: `T-02 depends on T-01's request-key store. For FR-7 and ADR-004, repeat a successful hold after a lost reply. Expect the same ID and exactly one active hold, including under concurrent retries.`

## Migration and operational checks

Link the approved migration, rollout and rollback workflows by diagram ID and revision. Identify compatibility windows, backfill order, destructive-change review and the last reversible step. Do not write a plan against a stale view.

| Phase and dependency | Planned action | Verification and expected result | Stop or rollback trigger | Recovery and reconciliation |
|---|---|---|---|---|
| {{compatibility, migration, rollout or monitoring}} | {{ordered change, cohort and prerequisite}} | {{contract check, data comparison or signal and window}} | {{threshold and authority}} | {{last safe version, restore or forward recovery, proof}} |

- **Operational readiness:** {{observability, alerts, runbooks, support needs and recovery checks}}.
- **Remaining risks:** {{impact, mitigation, responsibility if known and follow-up}}.
- **Source assumptions:** {{any unverified non-blocking source claims excluded from task requirements}}.
- **Unresolved questions:** {{non-blocking register IDs only; if a blocker appears, stop planning and return to validation}}.
- **Review history:** {{revision, coverage and dependency checks, feedback and corrections}}.
- **Resume:** {{next planning action or handoff reference}}.

**Complete when:** Every requirement has a task and check, dependencies are acyclic, paths are confirmed or proposed, and deployment and recovery have observable criteria. This plan records intended work, not executed results.
