# 07. Architecture decisions (ADR)

- **Purpose:** Make one significant choice explainable, traceable and reversible where possible.
- **Required inputs:** Decision question, constraints, evidence, alternatives, affected requirements and existing decisions.
- **Prerequisites:** Check the decision register and [HLD](06-solution-architecture.md) or supplied context. Confirm what changed before reopening an existing decision.
- **Output:** One [architecture decision record](../assets/adr-template.md) per significant decision.

## Evidence to inspect

Apply [discovery](discovery.md) to the decision register, supersession history, authority records, options, feasibility evidence, HLD, affected diagram sources, contract and schema revisions.

## Open questions to ask when unanswered

- Which alternatives were considered, including retaining the current design?
- What evidence supports the choice, and who can approve it?
- Which changed constraint, measurement or event should trigger reconsideration?

## Actions

1. Search for the same question under earlier names. Keep its stable ID for a proposal update. Allocate a new unused ID in the existing scheme for a new decision, for example `ADR-004`. Never renumber or recycle IDs.
2. State the problem, forces, hard limits and affected boundaries. Compare the viable options, including retaining the current choice. Explain the recommendation and capture the user's choice separately.
3. Write the decision, rationale, positive and negative consequences, mitigations, verification and measurable revisit triggers. Link the requirements, affected components, contracts and evidence.
4. Default to `Proposed`. If evidence conflicts with an accepted ADR, show the conflict, ask which source governs and propose a new ADR that would supersede it. The accepted decision still governs until replaced. Only after explicit acceptance of the successor record reciprocal links and the predecessor's status transition in the register without overwriting the accepted record.
5. Apply the [decision and change rules](definitions.md). Identify affected artifacts, reviews and approvals. In review mode, describe the proposed successor without changing either record.

## Diagrams and schemas to create or update

Link the ADR ID to affected [diagram IDs and elements](mermaid-lifecycle.md), relationships, schemas and exact versions in both directions. For significant changes link separate before/after views. Mark an unaccepted replacement as an option, not an approved target.

## Validation

Check the rationale against alternatives and cited constraints. Compare before and after with the claimed semantic delta. Ensure rejected options are absent from approved views and all affected references identify the correct revision.

**Decisions:** Retain, propose, reject or supersede with evidence. Never infer ADR acceptance from a design discussion or review.

**Evidence:** Cite the decision authority and revision if known, competing evidence, option comparison and requirement IDs.

## Exit criteria

The record contains one choice, a stable ID, evidenced status, reasoning, consequences, linked elements and revisit conditions. Conflicts and missing authority have Q-IDs.

**Blocked path:** Missing authority or an unresolved conflict keeps the successor Proposed. Hold dependent commitments and name the evidence or decision needed.

**Next:** In a full workflow, obtain [early independent senior review](11-architecture-validation.md) of the [HLD](06-solution-architecture.md) and significant ADRs. Only a current Pass permits [detailed design](08-detailed-design.md).

For any page or child page use [Confluence publishing](confluence-publishing.md).
