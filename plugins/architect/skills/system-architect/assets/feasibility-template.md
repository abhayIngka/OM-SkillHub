# {{yyyymmdd-hhmm}} {{Architecture Topic subject}} - Technical Feasibility

> *Instruction to be removed: Use the Ingka Architecture Topic structure to resolve whether a blocking capability or approach is technically possible. The verdict is Feasible (all known hard constraints can be met), Conditional (named uncertainties could change the outcome) or Blocked (no supported path meets a hard constraint). Feasibility never authorises planning. Completion check: the verdict follows from evidence, options stay distinct from target views, and each decisive uncertainty has a bounded experiment or an explicit blocker.*

| Field | Value |
|---|---|
| Status | {{Draft, Reviewed or Stale}} |
| Version | {{assessment revision}} |
| Owner | {{responsible for resolution, or Unknown}} |
| Reference | {{Jira key or source ID}} |
| Sources | {{requirements, constraints, dependency evidence and revisions}} |
| Verdict | {{Feasible, Conditional or Blocked}}, because {{decisive evidence and scope}} |
| Assumptions | {{unverified dependency claims and Q-IDs}} |
| Last updated | {{YYYY-MM-DD}} |
| Next action | {{next feasibility check}} |

## 1. Introduction

- **Purpose:** {{question this topic resolves and what it unblocks}}.
- **Stakeholders:** {{teams and roles that will use the outcome}}.
- **Trigger and urgency:** {{what is blocked and why now}}.
- **Key terms:** {{terms needed to read this topic}}.

## 2. Context

{{Significant business and architecture needs and constraints that apply when resolving the topic, with requirement IDs.}}

## 3. Design Goals

| Goal | Motivation | Measurement |
|---|---|---|
| {{goal used to judge alternatives}} | {{requirement or principle}} | {{observable criterion}} |

## 4. Solution Analysis

### 4.1 Constraint Assessment

> *Instruction to be removed: Show calculations where relevant, for example peak requests per second multiplied by calls per request, including retries, compared with a sourced quota.*

| Requirement / NFR | Hard limit or dependency | Available capability and evidence | Fit | Delivery impact | Mitigation and residual risk |
|---|---|---|---|---|---|
| {{ID}} | {{quota, network, skill, licensing, budget or migration limit and source}} | {{observed value or calculation with units}} | {{Supported, Uncertain or Failed}} | {{blocked work or sequencing}} | {{option and remaining exposure}} |

### 4.2 Option Views

| Option | Diagram ID and revision | Disputed flow shown | Designation |
|---|---|---|---|
| {{option name}} | {{catalogue entry}} | {{integration, failure or migration flow}} | {{Proposed}} |

### 4.3 Experiments

| Hypothesis | Timebox and authority | Method and environment | Pass criterion | Fail or inconclusive action | Result |
|---|---|---|---|---|---|
| {{testable claim}} | {{confirmed maximum duration, or Q-ID}} | {{load, observation point and procedure}} | {{metric, sourced threshold, unit and window}} | {{reject, narrow or gather evidence}} | {{actual evidence, or Not run}} |

## 5. Findings and Recommendations

- **Findings:** {{strengths and limits of each option}}.
- **Verdict conditions:** {{what would change the verdict and affected trace rows}}.
- **Recommendation:** {{Proposed next action and who needs the result}}.

## 6. Open Issues

> *Instruction to be removed: List only Q-IDs from the project register that affect this document. Do not create a second register.*

| Topic ID | Subject | Description and impact | Blocks | Resp | Status | Prio |
|---|---|---|---|---|---|---|
| {{Q-ID}} | {{short title}} | {{what is unknown and what it changes}} | {{section, check or gate}} | {{responsible for resolution, or Unknown}} | {{Open, Deferred or Answered}} | {{High, Medium or Low}} |

## 7. People Involved in Resolution

| Role | Name, role and organisation |
|---|---|
| Responsible for resolution | {{name, or Unknown}} |
| Other people involved | {{architects, engineers and specialists}} |

## 8. Revision History

| Date | Version | Description | Review and approval | Updated by |
|---|---|---|---|---|
| {{YYYY-MM-DD}} | {{revision}} | {{significant change and reason}} | {{reviewer, outcome and disposition, or pending}} | {{name or agent}} |
