# Implementation and Release Plan - {{approved capability}}

> *Instruction to be removed: Write only after both independent reviews pass, required diagram and schema checks are evidenced, the register has no blocking question and the user has explicitly approved this design revision. This plan records intended work, not executed results. Release phases follow the Ingka release plan order: Prerequisites, Live: Acceptance, Rollback: Acceptance, Live: Production, Rollback: Production. Completion check: every requirement has a task and a check, dependencies are acyclic, paths are confirmed or Proposed, and rollout and recovery have observable criteria.*

| Field | Value |
|---|---|
| Status | {{Draft, Reviewed or Stale; not execution progress}} |
| Version | {{plan revision}} |
| Owner | {{release owner, or Unknown}} |
| Reference | {{Jira key or epic}} |
| Sources | {{approved design set, requirement IDs, ADRs and contracts with exact revisions}} |
| Due date | {{agreed date, or not agreed}} |
| Assumptions | {{unverified non-blocking claims excluded from task requirements}} |
| Last updated | {{YYYY-MM-DD}} |
| Next action | {{next planning action or handoff}} |

## 1. Introduction

- **Goal:** {{observable result of the release}}. **Exclusions:** {{scope limits}}.
- **Owner:** {{who makes sure the release happens with all preparations done}}.
- **Who will be affected:** {{customers, co-workers or third parties and how they are informed}}.
- **When:** {{agreed release window and reason, or Unknown (Q-ID)}}.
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

| Phase | # | Task | Owner | Due date | Verification and stop trigger | Notes |
|---|---|---|---|---|---|---|
| {{Prerequisites, Live: Acceptance, Rollback: Acceptance, Live: Production or Rollback: Production}} | {{1}} | {{action and task IDs}} | {{role, or Unknown}} | {{date, or not agreed}} | {{check, signal, window and threshold}} | {{cohort, communication or dependency}} |

## 6. Migration and Operational Readiness

| Migration step | Prerequisite | Verification and expected result | Last reversible point | Recovery and reconciliation |
|---|---|---|---|---|
| {{compatibility, backfill or cutover}} | {{coexistence and order}} | {{data comparison or contract check}} | {{version or state}} | {{restore or forward recovery and proof}} |

- **Operational readiness:** {{observability, alerts, runbooks, support needs and recovery checks}}.
- **Remaining risks:** {{impact, mitigation, responsibility if known and follow-up}}.

## 7. Open Issues

> *Instruction to be removed: Non-blocking Q-IDs only. If a blocker appears, stop planning and return to validation.*

| Topic ID | Subject | Description and impact | Blocks | Resp | Status | Prio |
|---|---|---|---|---|---|---|
| {{Q-ID}} | {{short title}} | {{what is unknown and what it changes}} | {{section, check or gate}} | {{responsible for resolution, or Unknown}} | {{Open, Deferred or Answered}} | {{High, Medium or Low}} |

## 8. Contributors

| Role | Name, role and organisation |
|---|---|
| Responsible | {{architect or release owner, or Unknown}} |
| Contributors | {{engineering teams involved}} |

## 9. Revision History

| Date | Version | Description | Review and approval | Updated by |
|---|---|---|---|---|
| {{YYYY-MM-DD}} | {{revision}} | {{significant change; coverage and dependency checks}} | {{feedback and corrections, or pending}} | {{name or agent}} |
