# Implementation and Release Plan - {{approved capability}}

> *Instruction to be removed: Ingka Release Plan (AOL 466903328) with the task breakdown; write it only when the design is Ready. Rules and completion check in [12 Development handoff](../references/12-development-handoff.md).*

> *Instruction to be removed: Copy the [document control](_common/document-control.md) block; Status is document progress, not execution progress. Rename Reference to **Jira Reference** and add **Due date**, the Ingka Release Plan header fields; the date follows the [release-date rule](../references/12-development-handoff.md#validation).*

## 1. Introduction

- **Goal:** {{observable result of the release}}. **Exclusions:** {{scope limits}}.
- **Owner:** {{who makes sure the release happens with all preparations done}}.
- **Who will be affected:** {{customers, co-workers or third parties and how they are informed}}.
- **When:** {{release window and reason supplied by the PO or Engineering, with source, or Not set (owned by PO/Engineering)}}.
- **Shared constraints:** {{quality limits, compatibility guarantees and invariants applying to all tasks}}.

## 2. Gate Evidence

| Gate | Evidence and revision | Status |
|---|---|---|
| Early independent review | {{record}} | {{Pass, or blocked}} |
| Integrated independent review | {{record}} | {{Pass, or blocked}} |
| Required diagram and schema checks | {{catalogue evidence}} | {{complete, or blocked}} |
| Register free of blocking questions | {{register revision}} | {{clear, or blocked}} |
| Explicit user approval of this design revision | {{response and source}} | {{received, or blocked}} |

## 3. Work Breakdown

| Task ID | Independently verifiable outcome | Depends on | Produces for later tasks | Requirement and ADR | Design basis |
|---|---|---|---|---|---|
| {{T-01}} | {{one testable change}} | {{earlier task IDs and external prerequisites}} | {{interface or capability}} | {{FR / NFR and decision revisions}} | {{diagram, contract and schema IDs and revisions}} |

## 4. Task Details

> *Instruction to be removed: Repeat in dependency order. Split a task if its outcomes can be verified independently.*

### {{T-01}} - {{specific outcome}}

- **Basis:** {{trace row, requirement, acceptance criterion, ADR, diagram element, contract and dictionary IDs}}.
- **Affected modules:** {{responsibility, confirmed source and test paths, or Proposed locations}}.
- **Expected behaviour:** {{inputs, output, state change and failure behaviour}}.
- **Interfaces:** {{operation, schema version, constraints and consumer expectation}}.

| Step | Check or action | Expected result |
|---|---|---|
| 1. Establish the gap | {{acceptance or contract test and fixture}} | {{failure expected before the change and why}} |
| 2. Deliver the behaviour | {{smallest change to the named boundary}} | {{new behaviour and unchanged invariant}} |
| 3. Verify | {{confirmed command or test procedure, including a negative case}} | {{pass criteria, response, side effects and regression check}} |

## 5. Release Plan

> *Instruction to be removed: One table per Ingka phase, in this order. Notes hold the verification check, signal, window, threshold and stop trigger, then cohort, communication or dependency. Due Date follows the [release-date rule](../references/12-development-handoff.md#validation).*

### Prerequisites

| # | Task | Owner | Due Date | Notes |
|---|---|---|---|---|
| {{1}} | {{action and task IDs}} | {{role, or Unknown}} | {{supplied date and source, or Not set (owned by PO/Engineering)}} | {{check, signal, window, threshold and stop trigger}} |

### Live: Acceptance

| # | Task | Owner | Due Date | Notes |
|---|---|---|---|---|

### Rollback: Acceptance

| # | Task | Owner | Due Date | Notes |
|---|---|---|---|---|

### Live: Production

| # | Task | Owner | Due Date | Notes |
|---|---|---|---|---|

### Rollback: Production

| # | Task | Owner | Due Date | Notes |
|---|---|---|---|---|

## 6. Migration and Operational Readiness

| Migration step | Prerequisite | Verification and expected result | Last reversible point | Recovery and reconciliation |
|---|---|---|---|---|
| {{compatibility, backfill or cutover}} | {{coexistence and order}} | {{data comparison or contract check}} | {{version or state}} | {{restore or forward recovery and proof}} |

- **Operational readiness:** {{observability, alerts, runbooks, support needs and recovery checks}}.
- **Remaining risks:** {{impact, mitigation, responsibility if known and follow-up}}.

## 7. Open Issues

> *Instruction to be removed: Copy the [Open Issues block](_common/open-issues.md) here in full.*

## 8. Contributors

> *Instruction to be removed: Copy the [Contributors block](_common/contributors.md) here in full.*

## 9. Revision History

> *Instruction to be removed: Copy the default variant of the [Revision History block](_common/revision-history.md) here in full.*
