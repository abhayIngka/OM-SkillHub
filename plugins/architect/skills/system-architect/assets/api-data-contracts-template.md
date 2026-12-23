# Contract - {{boundary and version}}

- **Version:** {{document and wire/schema versions}}. **Status:** {{document status}}.
- **Sources:** {{requirement and ADR links, previous contract, consumer evidence and revisions}}.
- **Producer / consumers:** {{who sends, receives and owns the authoritative data}}.
- **Boundary:** {{operation, channel or dataset, transport, direction and delivery guarantees}}.
- **Authorization:** {{principal, permissions, resource scope, field restrictions and denial behavior}}.
- **Related views:** {{catalogue links and revisions for integration sequences, data lineage and logical ER, with action or blocked Q-ID}}.
- **Persistence:** {{link applicable [database schema](database-schema-template.md) and [data dictionary](data-dictionary-template.md) outputs by revision; distinguish confirmed transient data}}.

## Schema

Replace the example with the actual schema. Use OpenAPI for HTTP, AsyncAPI with channels and messages for events, or a suitable typed schema for data exchange. Include referenced types, constraints, required and nullable fields, defaults and relationships. Do not substitute a field list for a machine-readable contract.

Illustrative HTTP syntax only, not a project default: an authorized caller with write access to the resource requests a hold. Do not adopt sample fields, permissions, bounds or retry rules without evidence.

```yaml
openapi: 3.1.0
info: {title: Hold API, version: "1.0.0"}
paths:
  /holds:
    post:
      operationId: createHold
      description: Requires write access to the resource in the caller's tenant.
      security:
        - bearerAuth: []
      parameters:
        - name: Idempotency-Key
          in: header
          required: true
          schema: {type: string, minLength: 1, maxLength: 64, pattern: '^[A-Za-z0-9-]+$'}
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              additionalProperties: false
              required: [resourceId]
              properties:
                resourceId: {type: string, pattern: '^r-[0-9]+$', maxLength: 32}
            example: {resourceId: r-7}
      responses:
        '201':
          description: Created hold or replay of the same successful request
          content:
            application/json:
              schema:
                type: object
                additionalProperties: false
                required: [id, status]
                properties:
                  id: {type: string, pattern: '^h-[0-9]+$', maxLength: 32}
                  status: {type: string, enum: [held]}
              example: {id: h-7, status: held}
        '400': {$ref: '#/components/responses/Failure'}
        '401': {$ref: '#/components/responses/Failure'}
        '403': {$ref: '#/components/responses/Failure'}
        '409': {$ref: '#/components/responses/Failure'}
        '503': {$ref: '#/components/responses/Failure'}
components:
  securitySchemes:
    bearerAuth: {type: http, scheme: bearer}
  responses:
    Failure:
      description: Request failed; use the code to determine the next action.
      content:
        application/json:
          schema:
            type: object
            additionalProperties: false
            required: [code]
            properties:
              code:
                type: string
                enum: [invalid, unauthenticated, forbidden, conflict, unavailable]
```

## Behavior and examples

Replace the illustrative cases. Specify confirmed idempotency scope, key lifetime, ordering, retry limits and any pagination or delivery rules. Example only: scope the key to tenant, caller and operation for the agreed replay window; reauthorize on every replay.

| Input or condition | Expected output and durable effect | Consumer action |
|---|---|---|
| `POST /holds`, key `req-7`, `{"resourceId":"r-7"}` | `201 {"id":"h-7","status":"held"}`; one hold | Store the returned ID |
| Same key and payload after a lost reply | Same `201` and ID; no second hold | Treat as success |
| Empty body object `{}` | `400 {"code":"invalid"}`; no write | Correct input |
| Missing identity / insufficient access | `401 {"code":"unauthenticated"}` / `403 {"code":"forbidden"}`; no write | Obtain valid authorization or stop |
| Same key with different payload or resource already claimed by another request | `409 {"code":"conflict"}`; no write | Resolve conflict; no automatic retry |
| Temporary service failure | `503 {"code":"unavailable"}`; outcome uncertain | Retry with the same key within the retry budget |

## Data lifecycle and change

| Operation / event and payload path | Dictionary ID and transformation | Logical entity / invariant | Physical mapping or transient use | Consistency, ownership and evidence |
|---|---|---|---|---|
| {{versioned field}} | {{type, format and validation}} | {{business identifier and confirmed relationship}} | {{schema version, collection or blocked Q-ID}} | {{authorized writer, reader and source}} |

| Field / dataset | Source of truth and permitted writers | Sensitivity and copies | Retention and deletion | Integrity check |
|---|---|---|---|---|
| {{field or key}} | {{owner and update rule}} | {{classification, replicas and logs}} | {{limit, authority and purge method}} | {{constraint or reconciliation}} |

| Old / new producer and consumer pair | Compatibility and breaking change | Migration and backfill | Rollback or recovery | Contract test and expected result |
|---|---|---|---|---|
| {{versions and direction}} | {{reader behavior}} | {{order, validation and deprecation condition}} | {{last safe point and procedure}} | {{trace ID and assertion}} |

- **Verification:** {{schema validation, examples, consumer and persistence checks, actual results or not run}}.
- **Source assumptions:** {{unverified transport or compatibility claims and Q-IDs}}.
- **Unresolved questions:** {{register links for missing semantics, ownership, storage or migration decisions}}.
- **Review history:** {{revision, reviewer, compatibility findings and disposition or pending}}.
- **Resume:** {{next check or decision}}.

**Complete when:** The exchange schema resolves, examples and errors match it, lineage agrees with the applicable data model, repeated operations have defined outcomes and both sides can check compatibility and migration.
