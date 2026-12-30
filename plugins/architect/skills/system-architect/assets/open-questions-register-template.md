# Open Questions and Decisions Register - {{project}}

> *Instruction to be removed: One register for the whole project; rules and completion check in [discovery](../references/discovery.md#3-ask-and-record).*

> *Instruction to be removed: Copy the [document control](_common/document-control.md) block; omit Assumptions and replace Next action with **Next question**: the highest-impact blocking Q-ID and the decision it changes.*

## 1. Open Issues

> *Instruction to be removed: One row per question, not per appearance; Prio does not decide whether it blocks. Prio is High, Medium or Low; Resp runs the resolution, Authority decides; Status is Open, Deferred or Answered. Asked on is when the question was first asked; Needed by is when the blocked work needs the answer, only if the PO, the plan or the user supplied it (cite it), otherwise `Not set`. Dates live only in this register; per-document Open Issues tables keep the Ingka columns.*

| Topic Id | Stage | Subject | Description and impact | Evidence or conflict | Affected artefacts | Blocks | Resp / authority | Prio | Status | Asked on | Needed by | Answer and source | Decision reference |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| {{Q-001}} | {{first stage and later uses}} | {{one plain-language decision}} | {{what changes}} | {{sources and revisions, or missing fact}} | {{document, diagram and schema IDs}} | {{section, check or gate}} | {{names, or Unknown}} | {{priority}} | {{status}} | {{YYYY-MM-DD}} | {{YYYY-MM-DD and source, or Not set}} | {{answer with source and scope, or unanswered}} | {{ADR, SDD or AD ID, or pending}} |

## 2. Decision Log

> *Instruction to be removed: Ingka status is the ADR Status field value; Lifecycle status follows the [two-layer status model](../references/definitions.md#adr-status). ADR format is EA or Solution. Dashboard label is the label the ADR index filters on: `solution-scope-<scope>` for a Solution ADR; for an EA ADR the forum's label if it has one (observed: `om-adr` on OMM forum ADRs). For SDD and AD rows write `n/a` in ADR format, Ingka status and Dashboard label; their lifecycle status is Proposed until the reviewed document revision that contains them is approved.*

| Decision ID | ADR format | Date | Decision | Resolves | Authority and evidence | Ingka status | Lifecycle status | Dashboard label |
|---|---|---|---|---|---|---|---|---|
| {{ADR, SDD or AD ID}} | {{EA, Solution or n/a}} | {{YYYY-MM-DD}} | {{decision statement}} | {{Q-IDs}} | {{who decided and source}} | {{Status field value, or n/a}} | {{Proposed, Accepted, Rejected, Superseded or Deprecated}} | {{label, or n/a}} |

## 3. Question History

| Topic Id | Register revision | Prior answer and source | New evidence or changed scope | Transition and reason | Affected reviews / approvals |
|---|---|---|---|---|---|
| {{same Q-ID}} | {{revision}} | {{earlier answer, preserved}} | {{source and revision}} | {{for example Answered to Open}} | {{IDs requiring recheck}} |

## 4. Revision History

> *Instruction to be removed: Copy the default variant of the [Revision History block](_common/revision-history.md) here in full.*
