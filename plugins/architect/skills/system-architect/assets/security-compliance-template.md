# Security and Compliance Assessment - {{system and scope}}

> *Instruction to be removed: Ingka Security Baseline (CYBERSEC 1126712315) and Threat Modeling (SSEC 346917992) structures; an assessment, not certification. Rules and completion check in [10 Security and compliance](../references/10-security-compliance-review.md).*

> *Instruction to be removed: Copy the [document control](_common/document-control.md) block; Assumptions are excluded from conclusions. Add **Boundary** (systems, environments, parties and exclusions) and **Limits** (material not inspected, obligations awaiting confirmation).*

## 1. Introduction

- **Purpose and scope:** {{what is assessed and why}}.
- **Applicability:** {{confirmed data classes, jurisdictions, regulations and residency rules, with source or Q-ID}}.
- **Applies to Metal Ratings:** {{Bronze, Silver, Gold or Platinum, with source, or Unknown (Q-ID)}}.

## 2. Compliance Standards

> *Instruction to be removed: Privacy assessments are PbD (Ingka Privacy by Design, which includes the DPIA from 2026-04-13), TIA, LIA, BIA, CRA and ACA; confirm each one's applicability with its source, never assume it.*

| Standard, policy or assessment | Version and section | Applicability and source | Status and reference |
|---|---|---|---|
| {{internal policy, regulation, baseline or privacy assessment}} | {{revision}} | {{why it applies, or Unknown (Q-ID)}} | {{completed, in progress, not started or not applicable with evidence}} |

## 3. Data Classification and Trust

| Field or data class | Purpose, owner and authority | Source to destination / trust crossing | Access and isolation | Encryption and key responsibility | Retention and deletion |
|---|---|---|---|---|---|
| {{field names only}} | {{confirmed use and owner}} | {{include storage, logs, backups and transfers}} | {{identity, permission and resource scope}} | {{in transit and at rest}} | {{basis, lifetime, copies and deletion proof}} |

## 4. Threat Model

### 4.1 Use Cases

> *Instruction to be removed: Link a trust-boundary diagram for the scope, drawn as a Software Data Flow view, and any supplementary diagrams per use case.*

| ID | Use Case | Description |
|---|---|---|
| {{UC1}} | {{name}} | {{actor, data handled and diagram ID}} |

### 4.2 Threat Model Baseline

> *Instruction to be removed: Copy every row of the [SSEC baseline](../references/threat-model-baseline.md) and fill the team columns. Threat Category is M2M, User, Data store or Deployment; cover supply chain through Known Vulnerabilities and DevOps, and secrets through Cloud Security and IAM with the LLD vault reference.*

| Relevant for team? | Use Case(s) | Threat Category | Vulnerability category | Technology | Threat | Countermeasure | Verification | Severity | Jira Link |
|---|---|---|---|---|---|---|---|---|---|
| {{Yes, or No with reason}} | {{UC IDs}} | {{from baseline}} | {{from baseline}} | {{from baseline}} | {{from baseline}} | {{from baseline, or the team's control}} | {{test or evidence, or Not run}} | {{Critical, Major or Minor}} | {{key, or pending}} |

### 4.3 Digital-Product-Specific Threats and Countermeasures

| Use Case(s) | Threat | Countermeasure | Verification | Severity | Jira Link |
|---|---|---|---|---|---|
| {{UC IDs}} | {{attacker action and goal}} | {{control and enforcement location}} | {{test or evidence, or Not run}} | {{Critical, Major or Minor}} | {{key, or pending}} |

## 5. Baseline Settings

| Setting | Description | Firm Option (Recommended) | Flexible Option (Alternatives) |
|---|---|---|---|
| {{control or setting ID}} | {{testable obligation and policy section}} | {{required value or behaviour}} | {{permitted alternatives and conditions}} |

| Setting | Enforcement location | Evidence or Q-ID |
|---|---|---|
| {{ID}} | {{diagram ID, revision, step and component}} | {{design or implementation evidence, or gap}} |

- **Rationale:** {{why the firm or flexible option was chosen, and the security versus usability trade-off}}.

> *Instruction to be removed: Cover authorisation, data minimisation, audit event content, redaction, log access and restoration of retained data.*

## 6. Gaps and Remediation

| Control | Affected flow / trace ID | Gap and impact | Severity | Remediation | Verification and expected result | Responsibility |
|---|---|---|---|---|---|---|
| {{control ID}} | {{boundary or field}} | {{exposure}} | {{Critical, Major or Minor}} | {{action}} | {{recheck and result}} | {{confirmed owner, or Unknown}} |

## 7. Auditing and Compliance

- **Monitoring and audit:** {{how compliance is monitored and audited}}.
- **Exceptions and deviations:** {{documented exceptions, authority and expiry, or none}}.
- **Residual risks:** {{what remains and who can accept it}}.
- **Review and update process:** {{how often this assessment is reviewed and by whom}}.

## 8. Open Issues

> *Instruction to be removed: Copy the [Open Issues block](_common/open-issues.md) here in full.*

## 9. Contributors

> *Instruction to be removed: Copy the [Contributors block](_common/contributors.md) here in full.*

## 10. Revision History

> *Instruction to be removed: Copy the security baseline variant of the [Revision History block](_common/revision-history.md) here in full.*

## 11. References

- {{policy, standard, baseline or document used, by plain-text ID, title and revision}}.
