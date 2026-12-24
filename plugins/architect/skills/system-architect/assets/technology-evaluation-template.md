# {{yyyymmdd-hhmm-nn}} {{Architecture Topic subject}} - Technology Evaluation

> *Instruction to be removed: Use the Ingka Architecture Topic structure to compare solution alternatives, including reuse, no change, build and buy where viable. No hard failure may be hidden by a preference. The recommendation is Proposed and stays separate from the user's choice. Completion check: costs are sourced or Unknown, every viable alternative has an exit path, and the recommendation explains its decisive benefit over the next viable option.*

| Field | Value |
|---|---|
| Status | {{Draft, Reviewed or Stale}} |
| Version | {{evaluation revision}} |
| Owner | {{responsible for resolution, or Unknown}} |
| Reference | {{Jira key or source ID}} |
| Sources | {{current stack, supported versions, measurements and documented constraints with revisions}} |
| Assumptions | {{unverified support or cost claims; excluded from the ranking}} |
| Last updated | {{YYYY-MM-DD}} |
| Next action | {{choice or evidence still needed}} |

## 1. Introduction

- **Purpose:** {{decision question and stakeholders targeted}}.
- **Background:** {{required capability, current gap and impact of no change}}.
- **Terminology:** {{key terms}}.

## 2. Architecture Topic Context

- **Stack constraints:** {{mandated, prohibited, open for evaluation or Unknown by layer, with authority, version and support policy}}.
- **Comparison basis:** {{same workload, support horizon, cost units and trace IDs for all options}}.

## 3. Design Goals and Principles

| Goal or principle (ID) | Description / motivation / implication |
|---|---|
| {{DG-01 or DP-01: statement}} | {{why it matters and how it constrains the choice}} |

## 4. Solution Analysis

### 4.1 Overview of Solution Alternatives

- **Alternative A:** {{name, including reuse or no change}}.
- **Alternative B:** {{name}}.

### 4.2 Decisions and Assumptions Valid for All Alternatives

| Decision / assumption (ID) | Description / motivation / implication |
|---|---|
| {{AD-01: statement}} | {{text, motivation and risk}} |

### 4.3 Hard Constraints

| Alternative | Mandatory requirement | Evidence | Result | Consequence |
|---|---|---|---|---|
| {{alternative}} | {{ID and threshold}} | {{cited capability or gap}} | {{Passes, Fails or Unknown}} | {{admit, exclude with reason, or hold for proof}} |

### 4.4 Viable Alternatives

| Alternative | Functional / NFR fit | Adoption and running cost | Operations and developer experience | Supportability | Lock-in | Exit strategy |
|---|---|---|---|---|---|---|
| {{viable alternative}} | {{trade-off and IDs}} | {{basis, units, migration and unknowns}} | {{set up, test, monitor and recover}} | {{maintenance, skills and lifecycle}} | {{coupled interface or data}} | {{export, replace and roll back}} |

## 5. Evaluation of Solution Alternatives

### 5.1 Analysis of Advantages and Disadvantages

| Alternative | Advantages | Disadvantages | Risks |
|---|---|---|---|
| {{alternative}} | {{benefits against design goals}} | {{costs against design goals}} | {{risk and mitigation}} |

### 5.2 Recommendation

- **Proposed recommendation:** {{alternative and decisive benefit; explain if only one survived}}.
- **What would reverse it:** {{measurable threshold or new fact and the replacement option}}.
- **Confirmed selection:** {{chosen approach, versions, rationale and explicit source, or pending; not design approval}}.

## 6. Open Issues

> *Instruction to be removed: List only Q-IDs from the project register that affect this document. Do not create a second register.*

| Topic ID | Subject | Description and impact | Blocks | Resp | Status | Prio |
|---|---|---|---|---|---|---|
| {{Q-ID}} | {{short title}} | {{what is unknown and what it changes}} | {{section, check or gate}} | {{responsible for resolution, or Unknown}} | {{Open, Deferred or Answered}} | {{High, Medium or Low}} |

## 7. People Involved in Resolution

| Role | Name, role and organisation |
|---|---|
| Responsible for resolution | {{name, or Unknown}} |
| Architects, engineers and SMEs involved | {{names and roles}} |
| Requirement expertise involved | {{names and roles}} |

## 8. Revision History

| Date | Version | Description | Review and approval | Updated by |
|---|---|---|---|---|
| {{YYYY-MM-DD}} | {{revision}} | {{significant change and reason}} | {{reviewer, outcome and disposition, or pending}} | {{name or agent}} |
