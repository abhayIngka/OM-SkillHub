# Security and compliance assessment - {{system and scope}}

- **Version:** {{assessment revision}}. **Status:** {{document status}}.
- **Sources:** {{design, contracts, data inventory, applicable policy sections and revisions}}.
- **Boundary:** {{systems, environments, parties and exclusions}}.
- **Limits:** {{material not inspected, obligations awaiting confirmation and effect on conclusions}}. This assessment is not certification.
- **Applicability:** {{confirmed data classes, jurisdiction, regulation and residency rules with source or Q-ID}}.

## Data and trust

| Field or data class | Purpose, owner and authority | Source to destination / trust crossing | Access and isolation | Encryption and key responsibility | Retention and deletion |
|---|---|---|---|---|---|
| {{field names only}} | {{confirmed use and owner}} | {{include storage, logs, backups and transfers}} | {{identity, permission and resource scope}} | {{in transit and at rest}} | {{basis, lifetime, copies and deletion proof}} |

## Control locations

Reference trust boundaries, sensitive data flows and authentication/authorization sequences. In review-only work propose annotations here without editing the views.

| Diagram ID, revision and step | Field / dictionary ID | Identity, role and tenant boundary | Control and enforcement location | Evidence or blocked Q-ID |
|---|---|---|---|---|
| {{catalogue link and crossing}} | {{data class, not a value}} | {{principal and permitted action}} | {{control ID and component}} | {{source or missing proof}} |

## Control decisions

| Control and source | Affected flow / trace ID | Required behavior | Design or implementation evidence | Gap and impact | Remediation and verification |
|---|---|---|---|---|---|
| {{policy version and section or unconfirmed}} | {{boundary or field}} | {{testable obligation}} | {{class, revision and citation}} | {{severity and exposure}} | {{action, confirmed responsibility, recheck and expected result}} |

Include authorization, data minimization, audit event content, redaction, log access and restoration of retained data. Explain why a control does not apply rather than dropping it.

Example only: `A design calls for deletion from the main store but does not address retained copies. Record the missing retention basis and request evidence of the deletion and restore procedure.`

- **Residual risks:** {{what remains, who can decide and any documented exception}}.
- **Source assumptions:** {{unconfirmed applicability claims excluded from conclusions}}.
- **Unresolved questions:** {{register links for missing authority, classification, control text or proof}}.
- **Review history:** {{revision, reviewer, findings, changes and recheck evidence or pending}}.
- **Resume:** {{next control or evidence request}}.

**Complete when:** Each sensitive flow maps to applicable obligations, evidence or a stated gap, and every material remediation has a recheck. No invented policy or implied certification.
