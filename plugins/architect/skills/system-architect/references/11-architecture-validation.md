# 11. Architecture validation

- **Purpose:** Obtain an independent technical verdict on a known revision before relying on it.
- **Required inputs:** Exact artifact revisions, PRD and AC, constraints, NFRs, traceability, register, diagram catalogue and verification evidence, relevant prior findings and changes since review.
- **Prerequisites:** Fix the review scope below. Identify the authors and confirm independence. For integrated review check the current early review and inspect all applicable package artifacts.
- **Output:** [Architecture review record](../assets/architecture-review-template.md) per gate, separate from the reviewed artifacts.

| Scope | What to send | What it can establish |
|---|---|---|
| Early, before 08 | [HLD](06-solution-architecture.md), significant [ADRs](07-architecture-decisions.md) and the requirements packet | Whether detailed design can begin |
| Integrated, at 11 | Exact design set including early evidence, LLD, editable diagrams, renders, schemas, dictionary, contracts, controls, deployment, migration and recovery | Whether this revision can go to the user for design approval |
| Focused review | Requested artifact, relevant dependencies and acceptance criteria | Findings for that scope only, not a package verdict |

## Evidence to inspect

Use [discovery](discovery.md) to compare the reviewed, approved and working revisions, open questions, impact list and review history. Confirm which source each render represents. Include relevant source excerpts and prior resolutions in the review packet.

## Open questions to ask when unanswered

- Do the views match the PRD, NFRs, decisions, schemas and API/event contracts? Which source governs a discrepancy?
- How is each failed or repeated operation recovered, and what evidence supports that outcome?
- Which questions, inconsistent revisions, rechecks or approvals still block this gate?

## Actions

1. Request a **senior software architect independent of the authors**. A human senior reviewer qualifies. For permitted delegation, use a fresh reviewer, the most capable model allowed for high-risk work, and a narrow brief with source excerpts, exact revisions, PRD, constraints, AC and expected findings format. Disclose limitations. Do not prescribe the verdict.
2. **First, check coverage.** Have the reviewer walk every FR, NFR and acceptance condition through question or decision, ADR, view revision, component, exchange, entity or schema and verification. Report omissions, contradictions, unsupported claims and elements without a requirement.
3. **Then, check design quality.** Reconcile diagrams, ADRs, LLD, schemas, deployment and operations. Challenge unnecessary complexity, coupling, data ownership, transaction boundaries, security, NFR feasibility, partial failures, recovery and migration safety. Cover the template's mandatory Pass 2 rows, worded from the Ingka Solution Architecture Design checklist (EARCH 171626524): simpler alternative, retries and duplicate execution, migration with co-existence and rollback, data ownership, observability, security boundaries, Make vs Buy, global and market support, runtime location, and the [ADR consistency checks](07-architecture-decisions.md#content-rules). Run the High checks of the [NFR area checklist](nfr-area-checklist.md) for the applicable areas. Have the independent senior reviewer trace a normal journey and a failure/retry end to end.
4. Record each finding as `severity | artifact and section | evidence | impact | correction | recheck`. Include a stable finding ID and affected diagram ID, revision and element or schema version. Reconcile conflicting feedback against cited evidence; ask which source governs unresolved conflicts. Capture both passes even if there are no findings, and then state "No findings" for the reviewed scope and revisions explicitly. A re-review covers only the sections changed since the reviewed revision and their dependencies.
5. For review-only work, return findings without edits. For authorized design work, revise affected artifacts and record resolution evidence. Obtain independent re-review of every Critical or Major correction, including affected dependencies. Reopen the early gate if its basis changed. Never close an item from an author's assertion.
6. Apply [review and readiness criteria](definitions.md). Record the technical verdict and design readiness separately, and end the record with the `VERDICT`, `BLOCKING`, `UNVERIFIED` and `REVIEWED_AT` lines; `Pending` stays the verdict of a self-review or an incomplete review. After integrated Pass with no blockers, present the exact reviewed revision and outstanding minor risks for explicit user approval. Record the response separately; requesting approval is not receiving it.

## Diagrams and schemas to create or update

Check the [catalogue and Mermaid evidence](mermaid-lifecycle.md) for every required view. Reuse the canonical sources, renders and schema links. In review-only mode identify blocked checks and proposed corrections without editing. In authorized revisions revalidate affected sources before independent re-review.

## Validation

Check syntax, exact-revision rendering, visual readability and architectural meaning separately. Compare both walkthroughs across components, trust boundaries, data lineage, states, contracts, keys and durable effects. Confirm each recovery path and NFR check has evidence. Check the register for unresolved blockers and the impact list for stale approvals.

**Decisions:** Pass the scoped review, request changes or keep review pending. Approval must identify the reviewed revision and cannot override a failed gate.

**Evidence:** Record reviewer independence, exact inputs, both review passes, findings, corrected revisions, recheck results and any user decision with its source.

## Exit criteria

The scoped verdict cites both walkthroughs, coverage, semantic and rendering evidence, findings and rechecks. A current independent Pass clears only its gate. Ready additionally requires no blocking gaps and explicit approval of the integrated design revision.

**Template completion check:** both passes, walkthroughs, independence, findings and verdict are reproducible; missing verification, blocking questions, stale approvals and open Critical or Major findings stay visible.

**Blocked path:** If no independent reviewer is available, supply a clearly labeled **Self-review - independent review pending** and a brief for a human senior reviewer. Block the gate. Open Critical or Major findings, unanswered blocking questions, missing required checks or stale evidence also block Ready. Material changes require fresh review and user approval.

**Next:** After early Pass return to [detailed design](08-detailed-design.md). After integrated Pass and explicit user approval, proceed to [development handoff](12-development-handoff.md). Stop after focused review.

For any page or child page use [Confluence publishing](confluence-publishing.md).
