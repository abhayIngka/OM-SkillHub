# Technical feasibility - {{capability and approach}}

- **Version:** {{assessment revision}}. **Status:** {{document status}}.
- **Sources:** {{requirements, design constraints, dependency evidence and revisions}}.
- **Verdict:** {{Feasible, Conditional or Blocked}} because {{decisive evidence and scope}}.
- **Option views:** {{catalogue links and revisions for disputed integration, failure or migration flows; label alternatives Proposed}}.

## Constraint and delivery assessment

| Requirement / NFR | Hard limit or dependency | Available capability and evidence | Fit or gap | Delivery impact | Mitigation and residual risk |
|---|---|---|---|---|---|
| {{ID}} | {{quota, network, skill, licensing, budget or migration limit and source}} | {{observed value or calculation with units}} | {{supported, uncertain or failed}} | {{blocked work or sequencing}} | {{evidenced option and remaining exposure}} |

Show the calculation where relevant, for example `peak requests/s x calls/request = required downstream calls/s`. Account for retries and compare with a sourced quota.

## Experiment - {{repeat for each decisive unknown}}

| Hypothesis | Timebox and source | Inputs and method | Pass criterion | Fail or inconclusive action |
|---|---|---|---|---|
| {{testable claim}} | {{confirmed maximum duration or Q-ID}} | {{representative environment, load, observation point and procedure}} | {{metric, sourced threshold, unit, window and next decision}} | {{reject, narrow or gather specific evidence}} |

Example format: `Compare the observed downstream call rate at the confirmed peak with the documented quota. If the peak is missing, register the question and hold the capacity verdict.`

- **Results:** {{actual evidence if supplied, otherwise not run}}.
- **Decision conditions:** {{what changes the verdict and affected trace rows}}.
- **Source assumptions:** {{unverified dependency claims and their evidence gaps}}.
- **Unresolved questions:** {{register IDs, blocked comparisons and smallest resolving checks}}.
- **Review history:** {{revision, reviewer and disposition or pending}}.
- **Resume:** {{next feasibility check}}.

**Complete when:** The verdict follows from evidence, options remain distinct from target views, and each decisive uncertainty has a bounded test with outcome criteria or an explicit blocker.
