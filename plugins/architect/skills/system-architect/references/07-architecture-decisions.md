# 07. Architecture decisions (ADR)

- **Purpose:** Make one significant choice explainable, traceable and reversible where possible.
- **Required inputs:** Decision question, approval body, constraints, evidence, alternatives, affected requirements and existing decisions.
- **Prerequisites:** Check the decision register and [HLD](06-solution-architecture.md) or supplied context. Confirm what changed before reopening an existing decision.
- **Output:** One ADR per [significant decision](definitions.md#decisions-and-change), in the Ingka format chosen below: [EA ADR](../assets/adr-template.md) or [Solution ADR](../assets/solution-adr-template.md).

## Choose the format

Choose the format from the approval body:

| Approval body | Format | ID |
|---|---|---|
| Data & Tech Council or an L2 Architecture Forum | **EA ADR**: [adr-template.md](../assets/adr-template.md) | `ADR-EA-<forum abbreviation>-<sequence>`. The template lists DTC, OMPAF, FCSAF, GMAF, NBEAF, TEAF, BSAF, PAF and DAF with a 3-digit sequence; OMAF uses 4 digits in practice. Use the allocation the forum gives; never invent one. |
| A solution design context, project or team | **Solution ADR**: [solution-adr-template.md](../assets/solution-adr-template.md) | `ADR-DDD-XXXXX-NNN`: DDD is the Digital Domain abbreviation, XXXXX the solution design context. Use the allocation the context gives. |

If the approval body is unknown, record a Q-ID and don't pick a format. The page title is `<ID> <ADR Title>`.

**Forum variant.** If the target forum keeps its own copy of the EA template, read that copy when drafting or publishing and follow its fields. The OMM copy (1318035441) removes `Jira Reference`, splits `Addendum` into `Addendum - Open Points` and `Addendum - Risks`, pre-fills the Approval Body and restricts the Digital Domain dropdown. If no copy exists, use EARCH v1.2 (1038583217). In both, the Overview and Decision Execution & Compliance tables are used for every ADR.

**Digital Domain values** (v1.2 dropdown; a forum copy may restrict them): Business Support, Core Services, Customer Relationships, Cyber Engineering, Digital & Remote Customer Meeting Points, Digital Platforms & Architecture, Fulfilment & Core Services, Fulfilment Planning, Fulfilment Unit Operations, Growth & Marketing, Home Imagination Platform, Marketing Activation, New Business, Omni Capabilities, Omni Meeting Points, Order Promise Management, People, Physical Customer Meeting Points, Sales Steering & Range, Technology Services.

## Where governance content goes

Use the existing Ingka fields; never add rows.

| Agent content | EA ADR field | Solution ADR field |
|---|---|---|
| Jira key | Jira Reference (forum variant: Related Decisions) | Jira Reference |
| Sources and supporting documents with revisions | Addendum | Problem Description, as references |
| Q-IDs | Addendum (forum variant: Addendum - Open Points) | Open Issues (Topic = Q-ID) |
| Risks with mitigation | Addendum (forum variant: Addendum - Risks), as "… — Mitigation: …" | Risks |
| User approach choice, decision authority evidence, version, status change, review outcome | Journal (`Date \| Event`) | Journal (`Date \| Description \| Updated by`) |
| Diagram and schema impact | Implications → Decision Implication, and Derived Requirements | Implications |
| Mitigation and verification | Implications → Limitation | Implications |

## Content rules

- List **Option 0 - Keep the current design** first, with the reason if it isn't viable. Use at most 4 options including Option 0, each with at most 4 bullets for Pros, Cons and Implications.
- In the EA ADR, open Decision Options with the template's "All options is to support:" line, then give Pros, Cons, Implications and *In summary* for each option.
- Keep Decision Proposal (WHAT), Rationale (WHY) and Proposed or Selected Decision (which option and its details) distinct. In the Solution ADR, Decision Proposal holds the decision with its rationale and assumptions.
- Limitation states what becomes harder.
- Fill Decision Summary only when the Status is `Approved` or `REJECTED`; otherwise write `Pending decision`. Write `Pending decision` in Decision Compliance Status until the ADR is `Approved`, then set Red, Amber or Green with evidence and update Last Updated.
- Length (a recommendation, not counting the Field Explanation column): Decision Summary about 60 words, Problem Description about 80 words, Rationale at most 6 bullets. Put longer analysis in a linked document under Addendum or Related Decisions.
- **Quick mode drafts** use the full Ingka format of the chosen template; write `Not yet assessed` in every non-mandatory field. Never create a separate ADR layout.
- **Consistency checks**, also run in [review Pass 2](11-architecture-validation.md): the page title, ID and ADR Title agree; once the Status is `Approved` or `REJECTED`, Decision Summary matches the selected decision, and before that it reads `Pending decision`; Problem Description and the options address the decision in the title; every `*` field is filled before the Status becomes `Decision ready`; Decision Compliance Status is set once the ADR is `Approved`.

## Evidence to inspect

Apply [discovery](discovery.md) to the decision register, supersession history, authority records, options, feasibility evidence, HLD, affected diagram sources, contract and schema revisions.

## Open questions to ask when unanswered

- Which body approves this decision, and does it keep its own copy of the ADR template?
- Which alternatives were considered, including retaining the current design?
- What evidence supports the choice?
- Which changed constraint, measurement or event should trigger reconsideration?

## Actions

1. Search for the same question under earlier names. Keep its stable ID for a proposal update. For a new decision use the ID the approval body or solution context allocates. Never invent, renumber or recycle IDs.
2. State the problem, forces, hard limits and affected boundaries. Compare the viable options, starting with Option 0. Explain the recommendation and capture the user's choice separately.
3. Write the decision, rationale, positive and negative consequences, mitigations, verification and measurable revisit triggers. Link the requirements, affected components, contracts and evidence.
4. A new ADR starts with the Status field `Early-stage`. If evidence conflicts with an accepted ADR, show the conflict, ask which source governs and propose a successor. Apply the [status model and supersession procedure](definitions.md#adr-status); the accepted decision governs until the successor is `Approved`.
5. Apply the [decision and change rules](definitions.md). Identify affected artifacts, reviews and approvals. In review mode, describe the proposed successor without changing either record.

## Diagrams and schemas to create or update

Link the ADR ID to affected [diagram IDs and elements](mermaid-lifecycle.md), relationships, schemas and exact versions in both directions. For significant changes link separate before/after views. Mark an unaccepted replacement as an option, not an approved target.

## Validation

Check the rationale against alternatives and cited constraints. Compare before and after with the claimed semantic delta. Ensure rejected options are absent from approved views and all affected references identify the correct revision.

**Decisions:** Retain, propose, reject or supersede with evidence. Never infer ADR acceptance from a design discussion or review.

**Evidence:** Cite the decision authority and revision if known, competing evidence, option comparison and requirement IDs.

## Exit criteria

The record contains one choice, a stable ID, an evidenced Ingka status, reasoning, consequences, linked elements and revisit conditions. Conflicts and missing authority have Q-IDs.

**Blocked path:** Missing authority or an unresolved conflict keeps the successor below `Approved`. Hold dependent commitments and name the evidence or decision needed.

**Next:** In a full workflow, obtain [early independent senior review](11-architecture-validation.md) of the [HLD](06-solution-architecture.md) and significant ADRs. Only a current Pass permits [detailed design](08-detailed-design.md).

For any page or child page use [Confluence publishing](confluence-publishing.md).
