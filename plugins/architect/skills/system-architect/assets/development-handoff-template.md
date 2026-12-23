# Development handoff - {{system and approved design revision}}

- **Version:** {{handoff revision}}. **Status:** {{document status}}.
- **Sources:** {{PRD and design set, exact revisions and authoritative locations}}.
- **Scope:** {{intended behavior, exclusions and technical constraints}}.
- **Readiness basis:** {{independent early and integrated reviews, blocking rechecks, cleared register and explicit user approval of the same design revision}}.

## Start here

| Artifact and link | Revision | What it governs | Dependencies or relevant sections |
|---|---|---|---|
| {{implementation plan}} | {{plan version}} | {{first verifiable outcome and order}} | {{entry conditions and task IDs}} |
| {{design or evidence}} | {{pinned version}} | {{responsibility, choice or guarantee}} | {{dependent modules, checks or decisions}} |

Index the HLD, ADRs, LLD, NFRs, controls, validation and traceability. Link the Open Questions and Decisions Register with current dispositions, the approved diagram catalogue, contracts, logical and applicable physical schema, migration design and data dictionary. Link existing sources rather than copying divergent versions.

## Editable diagrams and verification

| Catalogue entry and approved revision | Editable Mermaid source | Available render and format | Verification evidence | Dependent plan tasks |
|---|---|---|---|---|
| {{ID, title and revision}} | {{canonical .mmd or fenced block link}} | {{permitted reference at the same revision or unavailable}} | {{syntax, render, readability and meaning checks}} | {{task IDs and related schema or contract}} |

## Acceptance and dependencies

| FR / NFR and trace link | ADR / module | Prerequisite task or external dependency | Contract check | Acceptance test and expected result | Evidence still needed |
|---|---|---|---|---|---|
| {{ID and AC}} | {{decision and boundary}} | {{dependency and readiness signal}} | {{versions, producer and consumer}} | {{Given / When / Then, including failure}} | {{planned proof, not assumed pass}} |

Example only: `FR-7 -> ADR-004 -> T-02. Given a committed hold and a lost reply, when the caller repeats the same request, then the ID is unchanged and the stored count is one.`

## Transition and operations

Link the rollout, migration and rollback workflows, or cite a confirmed exclusion. Include backfill and reconciliation checks, irreversible limits and explicit review where required.

| Phase | Prerequisite and plan link | Success signal and window | Failure trigger | Recovery / rollback and verification |
|---|---|---|---|---|
| {{migration, rollout or operational readiness}} | {{coexistence, data checks and sequence}} | {{measure and threshold}} | {{stop condition}} | {{restore or reconcile, then prove consistency}} |

- **Operations:** {{monitoring, alerts, runbooks, support contacts if confirmed and responsibility gaps}}.
- **Remaining risks:** {{exposure, mitigation, escalation trigger and decision evidence}}.
- **Source assumptions:** {{unverified non-blocking claims explicitly excluded from the approved scope}}.
- **Unresolved questions:** {{non-blocking register IDs only; flag any change that invalidates the handoff}}.
- **Review history:** {{revision, reviewer, findings and disposition or pending}}.
- **Resume:** {{next documentation action, or handoff complete; execution belongs to Engineering}}.

**Complete when:** Engineering can resolve the approved artifacts, editable diagrams, available renders, schemas and checks, begin with a dependency-safe task and identify rollout limits, rollback and risks. No implementation, deployment, publication or attachment upload is implied.
