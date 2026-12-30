# Architecture Review - {{scope and design revision}}

> *Instruction to be removed: One review gate record (early, integrated or focused) against EA-Policy-SADP and the Solution Architecture Design checklist; rules and completion check in [11 Architecture validation](../references/11-architecture-validation.md).*

> *Instruction to be removed: Copy the [document control](_common/document-control.md) block. Rename Owner to **Reviewer**: independent senior architect and independence evidence, or `Self-review - independent review pending`. Add **Gate** (early, integrated or focused, with boundaries) and **Question for reviewer** (what the gate must establish, without suggesting a verdict).*

## 1. Review Packet

| Artefact | Exact revision and section | Applicable requirement / constraint | Changes since prior review |
|---|---|---|---|
| {{HLD, ADR, view, schema or other}} | {{revision}} | {{ID and acceptance condition}} | {{trigger, scope and impact list}} |

## 2. EA Policy Alignment

> *Instruction to be removed: Applicable is Yes, or No with a reason. Result is Aligned, Gap or Unknown.*

| Rule ID | Rule | Applicable | Evidence | Result | Finding ID |
|---|---|---|---|---|---|
| EA-RULE-SADP-BUREQ | Design is driven by structured business need and requirements | {{Yes or No}} | {{section and revision}} | {{result}} | {{ID or none}} |
| EA-RULE-SADP-DPREQ | Digital Product scope and ambitions are understood | | | | |
| EA-RULE-SADP-BUSCA | Design aligns with enterprise business capabilities | | | | |
| EA-SADP-EAPRI | Relevant EA principles, technology and data, are followed | | | | |
| EA-RULE-SADP-EABLU | Gaps and design goals in relevant architecture blueprints are addressed | | | | |
| EA-RULE-SADP-ADRA | Enterprise-level ADRs are referenced and followed | | | | |
| EA-RULE-SADP-DAIF | Data & AI Foundation and data product approach are followed | | | | |
| EA-RULE-SADP-LOGVI | A logical architecture view aligns with the AALM | | | | |
| EA-RULE-SADP-OFSYS | System capability dependency views use official SMC systems | | | | |
| EA-RULE-SADP-SINT | Individual integrations and integration scenarios are documented | | | | |
| EA-RULE-SADP-IPAPI | API classification and integration patterns use Ingka terminology | | | | |
| EA-RULE-SADP-SERVI | Application and technical services are described | | | | |

## 3. Requirements Coverage (Pass 1)

> *Instruction to be removed: Walk every FR, NFR and acceptance condition through the project trace table ([definition](../references/definitions.md#evidence-and-identity)). List only rows with a finding or proposed correction.*

- **Project trace table reviewed:** {{location and revision}}.
- **Affected trace rows:** {{requirement/NFR ID, omission, contradiction or unsupported element, and finding ID}}.

**Coverage result:** {{unmapped requirements, unsupported scope and gaps, or evidence of coverage}}.

## 4. Design Quality (Pass 2)

> *Instruction to be removed: Reconcile diagrams, decisions, LLD, contracts, deployment and controls. The named rows are mandatory; add rows for other complexity, coupling or NFR questions. Run the High checks of the [NFR area checklist](../references/nfr-area-checklist.md).*

| Check | Artefacts compared | Outcome and evidence | Finding ID |
|---|---|---|---|
| Simpler alternative: was a simpler design considered, and why was it rejected? | {{sections and revisions}} | {{Consistent, Conflicting or Unknown, with basis}} | {{ID or none}} |
| Retries and duplicate execution: are retries bounded and repeated operations idempotent or reconciled? | | | |
| Migration, co-existence and rollback: what is the "co-existence architecture"? Need for data migration? Ability to run side-by-side in same market? Rollback limits? | | | |
| Data ownership: what categories of Data need to be managed/persisted within Software Systems, and who owns and may write each? | | | |
| Observability: does each critical dependency have an SLI, SLO, alert and dashboard? | | | |
| Security boundaries: are identities and controls placed at every trust crossing of sensitive data? | | | |
| Make vs Buy: will existing Software Systems and Digital Products be used as base for development? If not, what are the assumptions on Make vs Buy? | | | |
| Global and market support: will the same software be able to support global market needs? | | | |
| Runtime location: where will runtime components need to be located to support needed response time, availability and scalability requirements? | | | |
| ADR consistency: do the ADRs pass the [consistency checks](../references/07-architecture-decisions.md#content-rules)? | | | |
| {{other quality question}} | | | |

| Walkthrough | View IDs, revisions and steps | Contract, entity and state | Expected result vs evidence | Finding / recheck |
|---|---|---|---|---|
| Normal journey | {{actor through durable effect}} | {{authorised operation, write and result}} | {{acceptance and NFR evidence}} | {{ID or supported conclusion}} |
| Failure / retry | {{fault point through recovery}} | {{partial effects, duplication rule and terminal state}} | {{recovery evidence or gap}} | {{ID or supported conclusion}} |

| Diagram ID and revision | Syntax | Rendering | Visual readability | Architectural meaning |
|---|---|---|---|---|
| {{catalogue entry}} | {{MCP result, or pending}} | {{same-source result, or pending}} | {{inspection, or unchecked}} | {{comparison with requirements, decisions, schema and contracts}} |

## 5. Final Validation Checklist

- [ ] Have significant solution design decisions been documented?
- [ ] Does documentation cover standard C4 diagrams on System Context and Container/Subsystem level?
- [ ] Have open issues and risks been documented?
- [ ] Have Solution Architecture Design outcome been communicated and anchored with relevant stakeholders?

## 6. Findings

> *Instruction to be removed: With no findings, write `No findings for <scope and revisions>` instead of the table. A re-review covers only the sections changed since the reviewed revision and their dependencies.*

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

```text
VERDICT: {{Pass | Changes required | Pending}}
BLOCKING: {{count of open Critical and Major findings}}
UNVERIFIED: {{claims not checked, or none}}
REVIEWED_AT: {{YYYY-MM-DD}} / {{artefact IDs and versions}}
```

## 9. Open Issues

> *Instruction to be removed: Copy the [Open Issues block](_common/open-issues.md) here in full.*

## 10. Revision History

> *Instruction to be removed: Copy the default variant of the [Revision History block](_common/revision-history.md) here in full.*
