# PRD review - {{product or capability}}

- **Version:** {{review revision}}. **Status:** {{document status}}.
- **Sources:** {{PRD link, exact revision and sections; supporting decisions}}.
- **Goal and success measure:** {{outcome, beneficiary and observable measure}}.
- **Scope:** {{included journeys}}. **Excluded:** {{explicit exclusions and source, or Unknown}}.
- **Decision authority:** {{who resolves scope and acceptance disputes, source or Q-ID}}.
- **Views:** {{catalogue links for the business workflow and confirmed system boundary, with action, revision and reason}}.

## Actors and critical journeys

| Actor | Trigger and precondition | Business rule / decision node | Intended outcome | Failure or interruption | FR / NFR IDs | AC or gap |
|---|---|---|---|---|---|---|
| {{role}} | {{starting state}} | {{rule source and workflow element}} | {{visible result}} | {{what the actor sees}} | {{original IDs}} | {{observable condition or Q-ID}} |

## Findings for the Product Owner

| Finding | Requirement and source sections | Ambiguity, contradiction or missing AC | Design impact | Decision needed | Answer and source |
|---|---|---|---|---|---|
| {{stable ID}} | {{cite both sides if conflicting}} | {{what cannot be inferred}} | {{boundary or check affected}} | {{one precise business choice}} | {{decision evidence or Unknown}} |

Example only: `FR-7 permits a retry; the AC do not say whether two holds may result. The answer changes the uniqueness rule.`

## Traceability

Link the project trace table. Start it here if absent, or return proposed rows separately in review mode. Use Q-IDs for unresolved facts, not invented technical choices.

| Requirement/NFR | Question or decision | ADR | Diagram ID and revision | Component | API/event | Entity or schema | Verification | Gap |
|---|---|---|---|---|---|---|---|---|
| {{ID and behavior}} | {{Q-ID or decision}} | {{record link}} | {{workflow and revision}} | {{confirmed boundary}} | {{exchange}} | {{model ID}} | {{Given / When / Then and evidence}} | {{blocked work and question}} |

- **Source assumptions:** {{unverified PRD claims linked to questions, not design inputs}}.
- **Unresolved questions:** {{register link, highest-impact business Q-ID and dependent work}}.
- **Review history:** {{revision, reviewer, feedback and disposition, or pending}}.
- **Resume:** {{next unresolved source or journey}}.

**Complete when:** Each requirement has a journey and check or named gap, workflow branches match the cited rules, and disputed business choices remain with the Product Owner.
