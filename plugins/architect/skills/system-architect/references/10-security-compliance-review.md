# 10. Security and compliance review

- **Purpose:** Assess documented protections and outstanding obligations without claiming certification.
- **Required inputs:** Data types, flows, identities, trust boundaries, deployment and contract revisions, and available organizational control sources.
- **Prerequisites:** Identify the review scope and applicable evidence from the [HLD](06-solution-architecture.md), [contracts](09-api-data-contracts.md) or equivalent. Confirm which policies and versions actually apply.
- **Output:** [Security and compliance matrix](../assets/security-compliance-template.md).

## Evidence to inspect

Follow [discovery](discovery.md) for applicable control texts, data classifications, jurisdiction and residency decisions, identity and tenant models, key responsibilities, audit evidence, deletion procedures and current trust and lineage views.

## Open questions to ask when unanswered

- Which data classes, regulations and residency obligations apply, and who established applicability?
- Which identities, roles and tenant boundaries govern each operation?
- What encryption, audit, retention and deletion obligations apply to each copy?
- Which evidence demonstrates the control at the stated location?

## Actions

1. Trace sensitive fields from collection to processing, storage, logs, exports, backups and deletion. Identify owners, purpose, classification, location, transfers and trust crossings. Use field names, not real values.
2. At each crossing map authentication, authorization, least privilege, tenant isolation and service identities. Describe protection in transit and at rest, key responsibility, audit events, log minimization, retention and deletion verification.
3. Map each applicable organizational control to its source, affected components and supporting evidence. Separate designed controls from observed implementation and verified operation. Mark unconfirmed obligations Unknown.
4. Record missing evidence and gaps, their impact, severity, proposed remediation, accountable party if confirmed, residual risk and the check needed to close each gap.
5. Reconcile controls with failure handling, availability, retention, recovery and migration. Escalate conflicting obligations to the appropriate authority rather than inventing an exception.
6. Model threats with the Ingka Threat Modeling structure (SSEC 346917992) as the template's Threat Model section prescribes: every [SSEC baseline row](threat-model-baseline.md) marked relevant or not, then the digital-product-specific threats, with a trust-boundary diagram drawn as a Software Data Flow view. STRIDE may serve only as an optional completeness cross-check here; never use it as a template category or column.
7. Confirm which privacy assessments apply (OneTrust Privacy Assessment Templates, PRIVOPS 494522948; the DPIA is part of PbD from 2026-04-13) and record the authority for each applicability decision.

## Diagrams and schemas to create or update

Locate trust boundaries, sensitive data flows, authentication and authorization sequences, and control locations in the [catalogue](mermaid-lifecycle.md). Annotate the affected steps and fields with control IDs where authorized. In review mode, return annotations separately by diagram ID, revision and element.

## Validation

Check that data classifications follow copies and transformations, actors have consistent permissions on normal and failed paths, and each control location has a source or a registered gap. Check claims against applicable evidence, not diagram labels alone.

**Decisions:** Which controls are evidenced, proposed, missing or not applicable with justification? What must change before the design can proceed?

**Evidence:** Cite policy sections and versions, design sections, approved exceptions and sanitized verification records under the [shared rules](definitions.md).

## Exit criteria

Sensitive flows, control locations and obligations have evidence or explicit gaps, and each remediation has a verification method. This is a design assessment, not a compliance certificate.

**Template rules and completion check:** explain why a control does not apply instead of dropping it. Each sensitive flow maps to applicable obligations, evidence or a stated gap, and every material remediation has a recheck.

**Blocked path:** If a required policy is unavailable, request the source and withhold the affected conclusion. Do not infer a policy, exemption or compliance from absence of evidence.

**Next:** In a full workflow, include the matrix in [integrated validation](11-architecture-validation.md).

For any page or child page use [Confluence publishing](confluence-publishing.md).
