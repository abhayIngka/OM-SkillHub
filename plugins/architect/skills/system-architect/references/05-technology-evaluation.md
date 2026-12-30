# 05. Technology evaluation

- **Purpose:** Recommend a sustainable approach, not simply a new tool.
- **Required inputs:** Decision to make, existing stack, constraints, confirmed quality and usage evidence, and candidate options.
- **Prerequisites:** Establish the [feasibility envelope](04-technical-feasibility.md) or equivalent. Check prior decisions before reopening a choice.
- **Output:** [Technology evaluation](../assets/technology-evaluation-template.md).

## Evidence to inspect

Use [discovery](discovery.md) on approved and prohibited technology lists, supported versions, lifecycle policies, existing dependencies, deployment configuration, operational evidence and applicable ADRs. Distinguish installed tools from mandated ones.

## Open questions to ask when unanswered

- Which parts of the technology stack are mandated, prohibited or open for evaluation?
- Which language, framework, runtime, database, cache or messaging choices are still undecided?
- What cloud or on-premises, identity provider, CI/CD and monitoring constraints apply?
- Which versions and support policies govern the decision?

## Actions

1. State the problem and the cost of doing nothing. Include reuse or no change where possible. Identify mandatory requirements before comparing preferences.
2. Screen each option against all hard constraints. Show why an option fails. Keep an unverified mandatory condition pending, not a pass. Compare only viable options in the recommendation.
3. Compare functional and NFR fit, adoption and running cost, operations, developer workflow, supportability, lock-in and exit strategy. Include migration, data portability and rollback. Use consistent workload and time horizons; identify unknown prices.
4. Prefer a proven, supportable choice where it meets the need. Explain the benefit that justifies any new operational or learning cost. State which evidence or threshold would reverse the recommendation.
5. Present two or three viable approaches when available. If only one remains, show the disqualifying constraints. Label the recommendation **Proposed** and wait for the user's choice. Record selections and unresolved choices separately. Neither is final design approval.

## Diagrams and schemas to create or update

Use [option views](mermaid-lifecycle.md) for alternative containers or deployments only where the visual comparison clarifies the decision. Compare reuse on the same boundary and scale. Link an existing view when sufficient; keep options separate from the chosen design.

## Validation

Check that each hard exclusion cites a binding limit, viable options use comparable evidence, support and cost claims are sourced, and no open technology choice appears selected in a diagram or schema.

**Decisions:** Which options survive, which is recommended, and which, if any, did the user choose?

**Evidence:** Cite existing code or deployment records, supported versions, pricing basis, documented limits and measured trials only when inspected. Use the [evidence classes](definitions.md).

## Exit criteria

Hard filters, trade-offs, option-view dispositions, recommendation and reversal criteria are visible. User choices have sources. A missing choice blocks only dependent work.

**Template rules and completion check:** compare reuse, no change, build and buy where viable; no hard failure may hide behind a preference. Costs are sourced or Unknown, every viable alternative has an exit path, and the recommendation explains its decisive benefit over the next viable option.

**Blocked path:** With no viable option, return to feasibility. With an unknown decisive limit, propose a bounded check. Do not declare an unchosen option selected.

**Next:** In a full workflow, [draft the HLD](06-solution-architecture.md) once the approach is chosen.

For any page or child page use [Confluence publishing](confluence-publishing.md).
