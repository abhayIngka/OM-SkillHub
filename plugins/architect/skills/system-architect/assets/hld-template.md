# High-level design - {{system or change}}

- **Version:** {{design revision}}. **Status:** {{document status}}.
- **Sources:** {{PRD, current-state map, NFRs, decisions and exact revisions}}.
- **Intent and boundary:** {{critical outcome, scope, exclusions and hard constraints}}.
- **Approach:** {{options, recommendation, user's choice and its evidence; not final approval}}.

## To-be views

Explain one journey from actor to durable outcome. Link the current baseline and options separately. Use the [Mermaid patterns](mermaid-diagram-types-template.md) for new diagrams and the [catalogue](diagram-catalogue-template.md) for actions and check evidence. Do not duplicate source blocks.

| View | Diagram ID, revision and canonical link | Required content | Decision or blocked Q-ID |
|---|---|---|---|
| C4 Level 1 System Context | {{view}} | {{actors, in-scope system and external relationships}} | {{boundary source}} |
| C4 Level 2 Container | {{view}} | {{logical applications, stores and interfaces}} | {{responsibility source}} |
| Deployment topology | {{view}} | {{approved environments, regions, zones and instances}} | {{hosting decision}} |
| Integration and data flows | {{views}} | {{direction, payloads, known protocols and sync/async behavior}} | {{contract IDs}} |
| Trust boundaries | {{view}} | {{identity, data classification and enforcement points}} | {{control source}} |

Example link notation: `D-006 r3, element C-02 -> ADR-004 -> NFR-2`. Use an actual project link and revision.

## Responsibilities

| Component | Responsibility and owner | Authoritative data / allowed writers | Trust crossing and contract | Why separate |
|---|---|---|---|---|
| {{name used in diagrams}} | {{one responsibility; owner or Unknown}} | {{data and invariants}} | {{identity, protocol, direction, sync or async}} | {{requirement or isolation benefit}} |

## Deployment and operations

| Logical container | Deployment unit and environment | Network and failure boundary | Scaling / failover evidence |
|---|---|---|---|
| {{Level 2 ID}} | {{confirmed mapping and topology element}} | {{zone and allowed crossings}} | {{ADR, configuration or Q-ID}} |

| Failure domain or dependency | Observable effect | Containment / degraded mode | Recovery and data check | Signal and operator action |
|---|---|---|---|---|
| {{zone, store or external system}} | {{affected journey}} | {{fallback or explicit refusal}} | {{restore, reconcile and verify}} | {{alert threshold, action and source}} |

- **Capacity and resilience:** {{load, headroom, redundancy, restoration objectives and evidence gaps}}.
- **Change safety:** {{migration order, coexistence, rollout signals and rollback limits}}.
- **Developer experience:** {{local setup, test seams, diagnosis and ongoing support cost}}.

## Design justification

| FR / NFR and trace row | Decision / ADR | Mechanism and component | Budget or invariant | Verification and evidence gap |
|---|---|---|---|---|
| {{ID and scenario}} | {{choice and trade-off}} | {{how the design works}} | {{limit, unit or rule}} | {{planned check vs observed evidence}} |

- **Source assumptions:** {{unconfirmed dependency or capacity claims linked to Q-IDs}}.
- **Unresolved questions:** {{register links for boundaries, owners and deployment decisions, impact and required evidence}}.
- **Review history:** {{revision, user feedback, independent early review reference and rechecks or pending}}.
- **Resume:** {{next ADR, revision or review needed}}.

**Complete when:** Required views have exact-revision checks, names and flows agree, logical and runtime boundaries are distinct and each choice traces to evidence. Show remaining risks and the early review state.
