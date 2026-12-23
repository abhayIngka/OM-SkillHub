# Technology evaluation - {{decision question}}

- **Version:** {{evaluation revision}}. **Status:** {{document status}}.
- **Sources:** {{current stack, supported versions, measurements, documented constraints and revisions}}.
- **Need:** {{required capability, current gap and impact of no change}}.
- **Comparison basis:** {{same workload, support horizon, cost units and trace IDs for all options}}.
- **Stack constraints:** {{mandated, prohibited, open for evaluation or Unknown by layer; authority, version and support policy}}.
- **Option views:** {{catalogue actions and container or deployment links only where they clarify the choice}}.

## 1. Hard constraints

| Option, including reuse or no change | Mandatory requirement | Evidence | Result | Consequence |
|---|---|---|---|---|
| {{candidate}} | {{ID and threshold}} | {{cited capability or gap}} | {{passes, fails or unknown}} | {{admit, exclude with reason or hold for proof}} |

## 2. Viable alternatives

| Option | Functional / NFR fit | Adoption and running cost | Operations and developer experience | Supportability | Lock-in | Exit strategy |
|---|---|---|---|---|---|---|
| {{viable option}} | {{trade-off and IDs}} | {{basis, units, migration and unknowns}} | {{setup, test, monitor and recover}} | {{maintenance, skills and lifecycle}} | {{coupled interface or data}} | {{export, replace and roll back}} |

## 3. Recommendation and choice

- **Proposed recommendation:** {{option and decisive benefit over the next viable option; explain if only one survived}}.
- **What would reverse it:** {{measurable threshold or new fact and replacement option}}.
- **Confirmed selections:** {{chosen approach, versions, rationale and explicit source, or pending; not design approval}}.
- **Source assumptions:** {{unverified support or cost claims, excluded from the ranking}}.
- **Unresolved questions:** {{Q-IDs for undecided choices, proof needed and affected views or schemas}}.
- **Review history:** {{revision, reviewer and outcome or pending}}.
- **Resume:** {{choice or evidence still needed}}.

Example only: `Prefer the existing store to avoid a second recovery procedure. Revisit if a representative trial cannot meet the agreed write budget.`

**Complete when:** No hard failure is hidden by a preference, costs are sourced or unknown, alternatives have exit paths and the recommendation is distinct from the user's choice.
