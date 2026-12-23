# Open Questions and Decisions Register - {{project}}

- **Version:** {{register revision}}. **Status:** {{document status}}.
- **Sources:** {{scope, current and approved revisions, applicable standards and decision records}}.
- **Next question:** {{highest-impact blocking ID and the decision it changes}}.

Use one register across stages. Add one row per decision, not per appearance of the same gap. Follow [discovery](../references/discovery.md). Link to these rows from project artifacts; do not copy this template into each stage.

| ID | stage | question | why it matters | evidence or conflict | affected artifacts | blocking for | owner if known | status | answer and source | decision/ADR link |
|---|---|---|---|---|---|---|---|---|---|---|
| {{Q-001}} | {{first stage and later uses}} | {{one plain-language decision}} | {{what changes}} | {{sources, sections and revisions, or missing fact}} | {{document, diagram and schema IDs}} | {{specific section, check or gate}} | {{confirmed authority or Unknown}} | {{Open, Deferred or Answered}} | {{exact answer with citation and scope, or unanswered}} | {{linked decision or pending}} |

Example only: `Q-001 | 09 | Which database engine and version are approved? | Determines the dialect | No approved engine in the decision set | Schema | Physical design and DDL | Unknown | Open | Unanswered | Pending`.

## Decision and review history

| Question ID | Register revision | Prior answer and source | New evidence or changed scope | Transition and reason | Affected reviews / approvals |
|---|---|---|---|---|---|
| {{same stable ID}} | {{revision}} | {{preserve the earlier answer}} | {{citation and revision}} | {{e.g. Answered to Open}} | {{IDs requiring recheck}} |

- **Unresolved questions:** {{prioritized IDs, blocked work and work still supported by evidence}}.
- **Resume:** {{last confirmed revisions and first unresolved dependency}}.

**Complete when:** Every gap is linked to its consequences, duplicate questions reuse IDs, answers have current sources and no Open or Deferred blocker is treated as resolved.
