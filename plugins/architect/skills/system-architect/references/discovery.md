# Architecture discovery

Run this before **each** stage, including a single diagram or schema request, review, revision and resume. The stage's questions are prompts for investigation, not a questionnaire. Never fill a gap with an assumption or decide on the user's behalf.

## 1. Establish the evidence

1. Identify the requested outcome, scope, environment and revision. Load the project [Open Questions and Decisions Register](../assets/open-questions-register-template.md), [diagram catalogue](../assets/diagram-catalogue-template.md) and current trace rows. On resume do this before asking anything again.
2. List the facts needed for this stage. Read the relevant available PRD and acceptance criteria, approved decisions, organizational standards, existing diagrams and editable sources, code and tests, API/event contracts, schemas, database migrations and deployment configuration. Follow dependencies only as far as needed to settle the question.
3. Cite the path, symbol or section and revision where available. Record missing access or version evidence. Check currency, authority, environment and scope. A past answer applies only while its basis still holds.
4. Separate **observed today**, **approved for the future**, **proposed** and **unknown** using the [evidence rules](definitions.md). An implementation, old diagram or test is not approval. If sources disagree on the same scope, show both citations and their consequences; ask which governs. Never choose the newest file by default.

## 2. Check impact before editing

For updates and changed inputs on resume, read the latest approved **and** working revisions, including manual edits. Identify the trigger and show this impact list **before editing anything**, including the register:

| Trigger and evidence | Approved / working revisions | Affected IDs and change in meaning | In-scope edits | Out-of-scope stale dependencies | Checks, review and approval to renew |
|---|---|---|---|---|---|
| {{changed rule or source}} | {{exact revisions or missing evidence}} | {{trace rows and dependent elements}} | {{canonical locations}} | {{IDs and reason; do not edit}} | {{required verification and gate}} |

Trace both directions through questions, requirements, diagrams, ADRs, contracts, schemas, dictionaries, controls, tests and handoff tasks. Preserve stable IDs, manual changes, history and unaffected content. Resolve editing conflicts before touching those sections. In review-only mode, return findings, proposed corrections and register/catalogue deltas **without editing**.

## 3. Ask and record

Use one project register, not a copy per stage. Record each gap, its affected artifacts and exactly what it blocks. Reuse stable IDs such as `Q-001` and cross-link decisions, not just conversation summaries. Add one row per question, not per appearance of the same gap; priority does not decide whether a question blocks work. **Register completion check:** every gap is linked to its consequences, duplicate questions reuse IDs, answers have current sources and no Open or Deferred blocker is treated as resolved.

| Status | Use | Next action |
|---|---|---|
| Open | Evidence is missing, unreliable or conflicting, or the user cannot answer | Record the gap and hold dependent work. |
| Deferred | The user defers a decision or requests evaluation first | Keep it unresolved. Evaluate only supported options; don't select one. |
| Answered | A current authoritative source or explicit user answer resolves the question | Cite the answer, revision and scope. Reuse it without asking again. |

Reopen an Answered question as Open under the **same ID** when its evidence changes. Retain the earlier answer and reason in history. An answer to a fact question is not approval of a design or ADR.

- Ask only what reliable current evidence does not answer. Start with the highest-impact blocker, in plain language, **one decision at a time**. Explain what the answer changes. If the authority is unclear, establish who can resolve it.
- Show viable options and trade-offs when useful. Label a recommendation **Proposed**, do not preselect an answer, and allow deferral or evaluation. A proposal cannot substitute for missing requirements, data or numeric limits.
- For a PRD that says only "build a customer portal", start with: **"Which user journeys must the first release support, and what is explicitly out of scope?"** This determines actors, boundaries and acceptance.
- When technology matters and policy does not answer: **"Which parts of the technology stack are mandated, prohibited or open for evaluation?"** This changes which options can be compared.

## 4. Limit work to what is supported

| Evidence state | Continue | Stop |
|---|---|---|
| Scope or targets missing | Record confirmed journeys or measurement definitions and the relevant Q-IDs | Dependent boundaries, numeric targets, budgets and technology choices |
| ER view and schema disagree | Cite both revisions, keys and conflicting cardinalities; request the governing relationship | Relationship edits, dependent schema and contract changes |
| Database engine or version undecided | Confirmed logical entities, relationships and dictionary entries only | Engine-specific physical design and DDL |
| Blocking answer Open or Deferred | Independent work supported by current evidence | Affected section, finalization, Ready and implementation planning |

Use `Unknown (Q-001)` beside an unresolved boundary. Do not fabricate a system, connection, field, cardinality, value or owner to complete a view. If no user is present, return prioritized questions and the work each blocks, not a set of defaults.

After resolution, update the in-scope sources and references, apply the [Mermaid lifecycle](mermaid-lifecycle.md), and reconcile [traceability and gates](definitions.md). Report semantic changes and stale dependencies. Material changes require renewed independent review and fresh approval of the revised design. No answer grants [publication rights](confluence-publishing.md).
