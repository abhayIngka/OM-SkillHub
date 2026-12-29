# Shared definitions and gates

## Evidence and identity

The product requirements document (PRD) defines scope. A functional requirement (FR) describes behavior; a non-functional requirement (NFR) describes a quality or constraint. Acceptance criteria (AC) are observable pass/fail conditions. The high-level design (HLD) assigns responsibilities and boundaries. An architecture decision record (ADR) explains a consequential choice. The low-level design (LLD) specifies interactions and invariants inside those boundaries.

| Evidence class | Use it for | Record |
|---|---|---|
| Observed | Something actually inspected or measured today, not proof of approval | Path and symbol, document revision and section, or measurement with environment and window |
| Required | A binding constraint, agreed limit or explicitly approved future choice | Authoritative source, requirement ID, decision and applicable revision |
| Proposed | An evidence-backed alternative, recommendation or planned check, not a default | Rationale, trade-offs and decision needed |
| Unknown | Missing, inaccessible or conflicting evidence | Question ID, effect and the smallest way to resolve it |

Never invent systems, relationships, fields, cardinalities, targets, approvals, measurements, tools, prices, owners or dates. An assumption in a source is a claim to verify, not a design input. Use `Not applicable` only with positive evidence of exclusion. A test definition is not a test result. A deployment diagram is not proof of deployment. Use synthetic examples, not secrets or personal data.

Keep supplied IDs. For unnumbered text use a stable local anchor such as `local:journey-1` with the source section; don't assign official PRD IDs. Keep **one** project trace table in the working output. Start it at the first relevant step, extend it as decisions settle and link to it from later outputs. Other outputs list only their **affected trace rows** (added, changed or gap) and link to the project trace table; never copy the table into them. In review mode return the affected rows as proposed corrections.

| Requirement/NFR | Question or decision | ADR | Diagram ID and revision | Component | API/event | Entity or schema | Verification | Gap |
|---|---|---|---|---|---|---|---|---|
| {{source ID and revision}} | {{Q-ID or sourced choice}} | {{ID and status}} | {{linked view and revision}} | {{responsible boundary}} | {{operation/message version}} | {{entity or schema version}} | {{check, expected result and evidence}} | {{missing proof and Q-ID}} |

Use one row per distinct path. Trace backwards too: identify components, views, contracts or fields with no requirement. Keep evidence next to the claim. For each output record version, status, source revisions, [question IDs and decisions](discovery.md), [view IDs and checks](mermaid-lifecycle.md), review history and the next unfinished action. A checkpoint identifies the exact artifact set, not just a step number.

## Decisions and change

A decision is **significant**, and needs an ADR, if it affects structure, an NFR, dependencies, an interface or construction technique, or if reversal is costly because it changes shared interfaces, ownership, trust, deployment or a quality guarantee. Routine implementation details stay with Engineering. The [ADR stage](07-architecture-decisions.md) chooses the Ingka ADR format.

### ADR status

ADR status has two layers. Keep them separate, and record the user's approach choice apart from both.

**Ingka Status field.** Write only these values into the Status field of either Ingka ADR format: `Early-stage`, `In progress`, `Decision ready`, `Decision pending`, `Conditionally Approved`, `Approved`, `REJECTED`. A new ADR, including a possible replacement, starts at `Early-stage`. `Approved` and `REJECTED` require an explicit decision by the approval body on this ADR revision; cite it in the Journal. Never write `Superseded` or `Deprecated` into the Status field.

**Lifecycle status.** Use it only in the register and in reporting. It follows the Ingka Architecture Note lifecycle:

| Ingka status | Lifecycle status |
|---|---|
| Early-stage, In progress, Decision ready, Decision pending, Conditionally Approved | Proposed |
| Approved (cited decision by the approval body) | Accepted |
| REJECTED | Rejected |
| Approved, and an accepted successor lists it under Superseded Decisions | Superseded |
| Approved, and the approval body retired it with no successor | Deprecated |

Keep a rejected ADR's reason and evidence; never reuse its ID.

**Supersession.** Never overwrite an accepted ADR; propose a successor that lists the predecessor under `Superseded Decisions`. The predecessor governs until the successor is `Approved`. Then add an additive Journal entry to the predecessor, "Superseded by <ID> on <date>", without changing its Status field or rationale, and record the lifecycle change in the register. Publishing that entry is a separate update under [Confluence publishing](confluence-publishing.md).

Follow the [pre-edit impact check](discovery.md) before any revision. A material change invalidates affected reviews and approvals. Mark dependent outputs stale in the impact list; do not carry approval to a different revision. Preserve unaffected decisions and manual edits. A changed publishing preview always requires new consent under [Confluence publishing](confluence-publishing.md).

## Review and readiness

Keep separate records for the approach choice, each technical review, explicit user design approval and any page-specific publishing permission. None grants another. Neither an unanswered question nor a rendered diagram is approval. Document progress as `Draft` while being prepared, `Reviewed` once the relevant review is recorded, or `Stale` when its basis changes. These are not readiness verdicts.

| Finding severity | Effect |
|---|---|
| Critical | The design risks serious harm such as data loss or breaching a mandatory boundary. Stop affected work. |
| Major | A requirement, interface, recovery path or important constraint is missing, inconsistent or unverifiable. Hold the gate. |
| Minor | A localized improvement that does not change feasibility. Record its disposition and residual risk. |

The [independent senior review](11-architecture-validation.md) has two gates: **early** (HLD and significant ADRs, before detailed design) and **integrated** (the exact design package at 11). A reviewer must not have authored the material. A human senior architect can satisfy either gate.

| Review verdict | Evidence required |
|---|---|
| Pending | Independent review or recheck absent, incomplete or stale, or blocking evidence outstanding for the scope. Self-review alone always leaves it pending. |
| Changes required | A Critical or Major finding is open. Fix it and obtain an independent re-review of the correction. |
| Pass | Independent coverage and quality checks on the current scope, required diagram and schema checks evidenced, no blocking questions, all Critical and Major findings resolved and independently rechecked, minor items dispositioned. |

Report design readiness using the first matching row. Name the reason and what would change it.

| Condition | Readiness | Consequence |
|---|---|---|
| Open or Deferred blocking question, missing or conflicting essential evidence, violated hard constraint, required diagram/schema check pending or failed, required review unavailable or stale at its gate, or unresolved Critical or Major finding | Blocked | Do not finalize the affected design or generate its plan. Name the exact question, check or re-review needed. |
| Evidence-backed work is partial, reviews are not yet due, or explicit approval of the reviewed revision is pending | Conditional | Continue only supported work; no implementation plan. |
| No unresolved blockers, traceability and required checks cover scope, material decisions and limits are settled, both reviews Pass, risks are dispositioned and the user explicitly approved this reviewed design revision | Ready | Produce the local plan and handoff, not the implementation. |

If evidence cannot establish a verdict, report `Blocked` and the missing proof. A focused result does not establish package readiness. `Feasible` at step 04 means all known hard constraints can be met; `Conditional` there means named uncertainties could change the outcome; `Blocked` means no supported path satisfies a hard constraint. Feasibility alone never authorizes planning.
