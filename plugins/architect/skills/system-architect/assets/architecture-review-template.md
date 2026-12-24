# Architecture Review - {{scope and design revision}}

> *Instruction to be removed: Record one review gate: early (HLD and significant ADRs, before detailed design), integrated (the exact design package) or focused. The reviewer must not have authored the material; a self-review stays labelled and leaves the verdict Pending. Do not edit reviewed artefacts; return proposed corrections. Apply the Ingka Solution Architecture Design Policy (EA-Policy-SADP) rules that fit the scope. Completion check: both passes, walkthroughs, independence, findings and verdict are reproducible; missing verification, blocking questions, stale approvals and open Critical or Major findings stay visible.*

| Field | Value |
|---|---|
| Status | {{Draft, Reviewed or Stale}} |
| Version | {{review record revision}} |
| Reviewer | {{independent senior architect and independence evidence, or Self-review - independent review pending}} |
| Gate | {{early, integrated or focused; boundaries and exclusions}} |
| Reference | {{Jira key or source ID}} |
| Sources | {{PRD and acceptance criteria, constraints, trace table, register, catalogue and prior findings with revisions}} |
| Question for reviewer | {{what this gate must establish, without suggesting a verdict}} |
| Last updated | {{YYYY-MM-DD}} |
| Next action | {{next correction, review or user decision}} |

## 1. Review Packet

| Artefact | Exact revision and section | Applicable requirement / constraint | Changes since prior review |
|---|---|---|---|
| {{HLD, ADR, view, schema or other}} | {{revision}} | {{ID and acceptance condition}} | {{trigger, scope and impact list}} |

## 2. EA Policy Alignment

> *Instruction to be removed: Applicable is Yes, or No with a reason. Result is Aligned, Gap or Unknown.*

| Rule ID | Rule | Applicable | Evidence | Result | Finding ID |
|---|---|---|---|---|---|
| EA-RULE-SADP-BUREQ | Design is driven by structured business need and requirements | {{Yes or No}} | {{section and revision}} | {{result}} | {{ID or none}} |
| EA-RULE-SADP-DPREQ | Digital Product scope and ambitions are understood | {{Yes or No}} | {{section and revision}} | {{result}} | {{ID or none}} |
| EA-RULE-SADP-BUSCA | Design aligns with enterprise business capabilities | {{Yes or No}} | {{section and revision}} | {{result}} | {{ID or none}} |
| EA-SADP-EAPRI | Relevant EA principles, technology and data, are followed | {{Yes or No}} | {{section and revision}} | {{result}} | {{ID or none}} |
| EA-RULE-SADP-EABLU | Gaps and design goals in relevant architecture blueprints are addressed | {{Yes or No}} | {{section and revision}} | {{result}} | {{ID or none}} |
| EA-RULE-SADP-ADRA | Enterprise-level ADRs are referenced and followed | {{Yes or No}} | {{section and revision}} | {{result}} | {{ID or none}} |
| EA-RULE-SADP-DAIF | Data & AI Foundation and data product approach are followed | {{Yes or No}} | {{section and revision}} | {{result}} | {{ID or none}} |
| EA-RULE-SADP-LOGVI | A logical architecture view aligns with the AALM | {{Yes or No}} | {{section and revision}} | {{result}} | {{ID or none}} |
| EA-RULE-SADP-OFSYS | System capability dependency views use official SMC systems | {{Yes or No}} | {{section and revision}} | {{result}} | {{ID or none}} |
| EA-RULE-SADP-SINT | Individual integrations and integration scenarios are documented | {{Yes or No}} | {{section and revision}} | {{result}} | {{ID or none}} |
| EA-RULE-SADP-IPAPI | API classification and integration patterns use Ingka terminology | {{Yes or No}} | {{section and revision}} | {{result}} | {{ID or none}} |
| EA-RULE-SADP-SERVI | Application and technical services are described | {{Yes or No}} | {{section and revision}} | {{result}} | {{ID or none}} |

## 3. Requirements Coverage (Pass 1)

| Requirement/NFR | Question or decision | ADR | Diagram ID and revision | Component | API/event | Entity or schema | Verification | Gap |
|---|---|---|---|---|---|---|---|---|
| {{source ID and acceptance criterion}} | {{Q-ID or sourced choice}} | {{ADR and revision}} | {{view and element}} | {{responsible boundary}} | {{versioned exchange}} | {{dictionary and schema version}} | {{test, expected outcome and evidence}} | {{conflict or omission}} |

**Coverage result:** {{unmapped requirements, unsupported scope and gaps, or evidence of coverage}}.

## 4. Design Quality (Pass 2)

> *Instruction to be removed: Reconcile diagrams, decisions, LLD, contracts, deployment and controls. Challenge complexity, coupling, ownership, NFR feasibility, security, failure recovery and migration safety.*

| Check | Artefacts compared | Outcome and evidence | Finding ID |
|---|---|---|---|
| {{quality question}} | {{sections and revisions}} | {{Consistent, Conflicting or Unknown, with basis}} | {{ID or none}} |

| Walkthrough | View IDs, revisions and steps | Contract, entity and state | Expected result vs evidence | Finding / recheck |
|---|---|---|---|---|
| Normal journey | {{actor through durable effect}} | {{authorised operation, write and result}} | {{acceptance and NFR evidence}} | {{ID or supported conclusion}} |
| Failure / retry | {{fault point through recovery}} | {{partial effects, duplication rule and terminal state}} | {{recovery evidence or gap}} | {{ID or supported conclusion}} |

| Diagram ID and revision | Syntax | Rendering | Visual readability | Architectural meaning |
|---|---|---|---|---|
| {{catalogue entry}} | {{MCP result, or pending}} | {{same-source result, or pending}} | {{inspection, or unchecked}} | {{comparison with requirements, decisions, schema and contracts}} |

## 5. Final Validation Checklist

- [ ] {{Significant solution design decisions are documented}}
- [ ] {{C4 System Context and Container views exist and pass their checks}}
- [ ] {{Open issues and risks are documented}}
- [ ] {{The outcome has been communicated to and agreed with the relevant stakeholders}}

## 6. Findings

| Finding ID | Severity | Artefact and section | Evidence | Impact | Correction | Recheck |
|---|---|---|---|---|---|---|
| {{F-01}} | {{Critical, Major or Minor}} | {{artefact, diagram ID and revision, element or schema locator}} | {{conflicting facts or gap}} | {{failed outcome}} | {{specific action}} | {{independent reviewer, corrected revision and result, or pending}} |

## 7. Deviations and Exceptions

> *Instruction to be removed: Repeat for each departure from a standard or principle. A request is not an approval, and an exception does not close a finding without a recheck.*

| Field | Value |
|---|---|
| ID | {{DEV-EA-number, if assigned; otherwise pending}} |
| Title | {{short statement}} |
| Date submitted / next review date | {{YYYY-MM-DD / YYYY-MM-DD}} |
| Status | {{Draft, Under review, Approved, Rejected or Closed}} |
| Business owner / digital owner / responsible architect | {{names or Unknown}} |
| Background | {{context}} |
| Deviation | {{what departs from which standard or principle}} |
| Rationale to deviate | {{why it is needed}} |
| Risk | {{impact, risk and consequences}} |
| Exception period | {{from and to dates, or not time-limited}} |
| Target design and corrective actions | {{remedy, responsibility and verification}} |
| Decision | {{who decided, when and decision statement, or pending}} |

## 8. Outcomes

- **Review verdict:** {{Pending, Changes required or Pass, with evidence for both passes}}.
- **User design approval:** {{explicit response, exact reviewed revision and source, or pending}}.
- **Design readiness:** {{Ready, Conditional or Blocked; reason and next gate}}.
- **Publishing permission:** {{not requested, or a separate page-specific record; never inferred}}.

## 9. Open Issues

> *Instruction to be removed: List only Q-IDs from the project register that affect this review. Do not create a second register.*

| Topic ID | Subject | Description and impact | Blocks | Resp | Status | Prio |
|---|---|---|---|---|---|---|
| {{Q-ID}} | {{short title}} | {{what is unknown and what it changes}} | {{section, check or gate}} | {{responsible for resolution, or Unknown}} | {{Open, Deferred or Answered}} | {{High, Medium or Low}} |

## 10. Revision History

| Date | Version | Description | Review and approval | Updated by |
|---|---|---|---|---|
| {{YYYY-MM-DD}} | {{revision}} | {{review round, revisions and corrections}} | {{independent rechecks and dispositions, or pending}} | {{name or agent}} |
