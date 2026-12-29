# {{yyyymmdd-hhmm-nn}} {{Architecture Topic subject}} - Technology Evaluation

> *Instruction to be removed: Ingka Architecture Topic, full (EARCH 118581461); rules and completion check in [05 Technology evaluation](../references/05-technology-evaluation.md).*

> *Instruction to be removed: Copy the [document control](_common/document-control.md) block; Assumptions are excluded from the ranking.*

## 1. Introduction

- **Purpose:** {{decision question and stakeholders targeted}}.
- **Background:** {{required capability, current gap and impact of no change}}.
- **Terminology:** {{key terms}}.

## 2. Architecture Topic Context

- **Stack constraints:** {{mandated, prohibited, open for evaluation or Unknown by layer, with authority, version and support policy}}.
- **Comparison basis:** {{same workload, support horizon, cost units and trace IDs for all options}}.

## 3. Design Goals and Principles

| Goal | Description / Motivation |
|---|---|
| {{statement <AG.yymmdd-hhmm-nn>}} | {{why it matters and how it judges alternatives}} |

| Challenge | Description / Risks |
|---|---|
| {{statement <AC.yymmdd-hhmm-nn>}} | {{what makes the choice hard}} |

| Principle / Rule | Description / Motivation |
|---|---|
| {{statement <AP.yymmdd-hhmm-nn>}} | {{why it applies and how it constrains the choice}} |

## 4. Solution Analysis

### 4.1 Overview of Solution Alternatives

- **Alternative A:** {{name, including reuse or no change}}.
- **Alternative B:** {{name}}.

### 4.2 Decisions and Assumptions Valid for All Alternatives

| Decision / Assumption | Description / Motivation / Implication |
|---|---|
| {{statement <AD.yymmdd-hhmm-nn>}} | {{description, motivation and implication or risk}} |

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

> *Instruction to be removed: Optional. Weights and scores need a stated basis and never override a hard constraint; costs use one period and unit for every alternative, or Unknown (Q-ID).*

| Criterion (design goal or principle) | Weight | {{Alternative A}} score | {{Alternative B}} score |
|---|---|---|---|
| {{AG or AP ID}} | {{weight and basis}} | {{score and evidence}} | {{score and evidence}} |

| Alternative | One-off cost | Running cost per period | Period and units | Total over horizon | Source |
|---|---|---|---|---|---|
| {{alternative}} | {{amount}} | {{amount}} | {{for example per month, EUR}} | {{total and horizon}} | {{quote or estimate, or Unknown (Q-ID)}} |

### 5.2 Recommendation

- **Proposed recommendation:** {{alternative and decisive benefit; explain if only one survived}}.
- **What would reverse it:** {{measurable threshold or new fact and the replacement option}}.
- **Confirmed selection:** {{chosen approach, versions, rationale and explicit source, or pending; not design approval}}.

## 6. Open Issues

> *Instruction to be removed: Copy the [Open Issues block](_common/open-issues.md) here in full.*

## 7. People Involved in Resolution

> *Instruction to be removed: Copy the full variant of the [People Involved in Resolution block](_common/people-involved.md) here in full.*

## 8. Revision History

> *Instruction to be removed: Copy the default variant of the [Revision History block](_common/revision-history.md) here in full.*
