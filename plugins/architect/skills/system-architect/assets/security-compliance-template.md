# Security and Compliance Assessment - {{system and scope}}

> *Instruction to be removed: Follow the Ingka Security Baseline and Threat Modeling structures. This assessment is not certification. Use field names and data classes, never real values. Applicable privacy assessments include Privacy by Design (PbD), Data Protection Impact Assessment (DPIA), Transfer Impact Assessment (TIA), Legitimate Interest Assessment (LIA), Business Impact Assessment (BIA), Country Risk Assessment (CRA) and Analytics Compatibility Assessment (ACA); their applicability must be confirmed, not assumed. Explain why a control does not apply instead of dropping it. Completion check: each sensitive flow maps to applicable obligations, evidence or a stated gap, and every material remediation has a recheck.*

| Field | Value |
|---|---|
| Status | {{Draft, Reviewed or Stale}} |
| Version | {{assessment revision}} |
| Owner | {{responsible architect or security champion, or Unknown}} |
| Reference | {{Jira key or source ID}} |
| Sources | {{design, contracts, data inventory and applicable policy sections with revisions}} |
| Boundary | {{systems, environments, parties and exclusions}} |
| Limits | {{material not inspected and obligations awaiting confirmation}} |
| Assumptions | {{unconfirmed applicability claims; excluded from conclusions}} |
| Last updated | {{YYYY-MM-DD}} |
| Next action | {{next control or evidence request}} |

## 1. Introduction

- **Purpose and scope:** {{what is assessed and why}}.
- **Applicability:** {{confirmed data classes, jurisdictions, regulations, residency rules and applicable metal rating, with source or Q-ID}}.

## 2. Compliance Standards

| Standard, policy or assessment | Version and section | Applicability and source | Status and reference |
|---|---|---|---|
| {{internal policy, regulation, baseline or privacy assessment}} | {{revision}} | {{why it applies, or Unknown (Q-ID)}} | {{completed, in progress, not started or not applicable with evidence}} |

## 3. Data Classification and Trust

| Field or data class | Purpose, owner and authority | Source to destination / trust crossing | Access and isolation | Encryption and key responsibility | Retention and deletion |
|---|---|---|---|---|---|
| {{field names only}} | {{confirmed use and owner}} | {{include storage, logs, backups and transfers}} | {{identity, permission and resource scope}} | {{in transit and at rest}} | {{basis, lifetime, copies and deletion proof}} |

## 4. Threat Model

### 4.1 Use Cases

| ID | Use case | Description | Diagram ID and revision |
|---|---|---|---|
| {{UC-01}} | {{name}} | {{actor and data handled}} | {{trust boundary or sequence view}} |

### 4.2 Threats and Countermeasures

| Use case | Threat category | Vulnerability category | Technology | Threat | Countermeasure | Verification | Severity | Tracking reference |
|---|---|---|---|---|---|---|---|---|
| {{UC-ID}} | {{authentication, authorisation, injection, data exposure, availability or other}} | {{category}} | {{web, mobile, service-to-service, database or other}} | {{attacker action and goal}} | {{control and enforcement location}} | {{test or evidence, or Not run}} | {{Critical, Major or Minor}} | {{Jira key, or pending}} |

## 5. Security Controls

| Control or setting | Description and source | Firm option (recommended) | Flexible option and rationale | Enforcement location | Evidence or Q-ID |
|---|---|---|---|---|---|
| {{control ID}} | {{testable obligation and policy section}} | {{required value or behaviour}} | {{permitted alternative, trade-off and conditions}} | {{diagram ID, revision, step and component}} | {{design or implementation evidence, or gap}} |

> *Instruction to be removed: Cover authorisation, data minimisation, audit event content, redaction, log access and restoration of retained data.*

## 6. Gaps and Remediation

| Control | Affected flow / trace ID | Gap and impact | Severity | Remediation | Verification and expected result | Responsibility |
|---|---|---|---|---|---|---|
| {{control ID}} | {{boundary or field}} | {{exposure}} | {{Critical, Major or Minor}} | {{action}} | {{recheck and result}} | {{confirmed owner, or Unknown}} |

## 7. Auditing and Review

- **Monitoring and audit:** {{how compliance is monitored and audited}}.
- **Exceptions and deviations:** {{documented exceptions, authority and expiry, or none}}.
- **Residual risks:** {{what remains and who can accept it}}.
- **Review cadence:** {{how often this assessment is reviewed and by whom}}.

## 8. Open Issues

> *Instruction to be removed: List only Q-IDs from the project register that affect this document. Do not create a second register.*

| Topic ID | Subject | Description and impact | Blocks | Resp | Status | Prio |
|---|---|---|---|---|---|---|
| {{Q-ID}} | {{short title}} | {{what is unknown and what it changes}} | {{section, check or gate}} | {{responsible for resolution, or Unknown}} | {{Open, Deferred or Answered}} | {{High, Medium or Low}} |

## 9. Contributors

| Role | Name, role and organisation |
|---|---|
| Responsible | {{architect or security champion, or Unknown}} |
| Contributors | {{security, privacy and engineering specialists consulted}} |

## 10. Revision History

| Date | Version | Description | Review and approval | Updated by |
|---|---|---|---|---|
| {{YYYY-MM-DD}} | {{revision}} | {{significant change and reason}} | {{reviewer, findings, changes and recheck evidence, or pending}} | {{name or agent}} |
