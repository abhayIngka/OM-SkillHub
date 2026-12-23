# Mermaid source patterns

Select one pattern per confirmed need. These are synthetic syntax examples, not project facts, approved designs or verified renders. Replace all sample actors, technologies, protocols, data, relationships and behavior with evidence. Omit unsupported elements and link gaps to question IDs. Do not copy this library into the project.

For each source, complete the [catalogue entry](diagram-catalogue-template.md): ID, title, scope, designation, location, revision, status, source links, open questions and review history. Apply the [Mermaid lifecycle](../references/mermaid-lifecycle.md) to the exact edited source. Use either one fenced block or the body alone in a `.mmd` file.

## C4 Level 1 - system context

Show actors, the system in scope and confirmed external systems, not its internals.

```mermaid
C4Context
    title System S - context
    Person(actor, "Actor A", "Submits a request")
    System(systemS, "System S", "Handles requests")
    System_Ext(external, "System X", "Provides a decision")
    Rel(actor, systemS, "Submits request", "HTTPS")
    Rel(systemS, external, "Requests decision", "HTTPS")
```

## C4 Level 2 - containers

Show logical application and data boundaries. Do not infer deployment instances from this view.

```mermaid
C4Container
    title System S - containers
    Person(actor, "Actor A")
    System_Boundary(systemS, "System S") {
        Container(api, "Request service", "Web API", "Handles requests")
        ContainerDb(store, "Record store", "Relational database", "Owns records")
    }
    System_Ext(external, "System X")
    Rel(actor, api, "Submits request", "HTTPS")
    Rel(api, external, "Requests decision", "HTTPS")
    Rel(api, store, "Writes record", "SQL")
```

## C4 Level 3 - components

Expand one significant container and show the interfaces crossing its boundary.

```mermaid
C4Component
    title Request service - components
    Container_Boundary(api, "Request service") {
        Component(handler, "Handler", "Controller", "Validates input")
        Component(writer, "Writer", "Repository", "Saves records")
    }
    System_Ext(external, "System X")
    ContainerDb(store, "Record store", "Relational database")
    Rel(handler, external, "Requests decision", "HTTPS")
    Rel(handler, writer, "Submits validated record")
    Rel(writer, store, "Writes record", "SQL")
```

## C4 Level 4 - code

Use only when a confirmed class or interface detail resolves a design question.

```mermaid
classDiagram
    class Handler {
        +submit(Request) Result
    }
    class Writer {
        <<interface>>
        +save(Record) Result
    }
    Handler --> Writer : saves validated record
```

## Deployment topology

Map each runtime instance to its logical container, actual environment and known zone.

```mermaid
C4Deployment
    title Environment E - deployment
    Deployment_Node(zoneA, "Application zone", "Network zone") {
        Container(apiInstance, "Request service", "Web API")
    }
    Deployment_Node(zoneB, "Data zone", "Network zone") {
        ContainerDb(storeInstance, "Record store", "Relational database")
    }
    Rel(apiInstance, storeInstance, "Writes record", "SQL")
```

## C4-style flowchart (fallback)

Use only when native C4 is unsupported and the approved endpoint supports flowcharts. Preserve the corresponding native view's level, boundaries and relationships, not both source variants.

```mermaid
flowchart LR
    actor["Actor A"]
    subgraph systemS["C4-style flowchart (fallback) - Level 2: System S"]
        api["Request service - Web API"]
        store[("Record store - relational database")]
    end
    external["System X - external"]
    actor -->|"Submits request - HTTPS"| api
    api -->|"Requests decision - HTTPS"| external
    api -->|"Writes record - SQL"| store
```

## Business workflow, activity or operational flow

Name the actor, decision, guard, successful outcome and exception. For migration or rollback, show checks and stop conditions.

```mermaid
flowchart TD
    A["Actor A"] -->|"Submits request"| B{"Input valid?"}
    B -->|"Yes"| C["Process request"]
    B -->|"No"| D["Return validation error"]
```

## Trust crossing, integration or data lineage

Label control locations, data transformations, direction and known protocol. Do not include record values.

```mermaid
flowchart LR
    A["Actor A"] -->|"Request - HTTPS"| B
    subgraph S["Service trust boundary"]
        B["Authorize request"] -->|"Permitted fields"| C["Map input to record"]
    end
    C -->|"Validated record - SQL"| D[("Record store")]
```

## Sequence - success

Use the actual producer, consumer, operation and durable effect. Include the acknowledgement.

```mermaid
sequenceDiagram
    actor A as Actor A
    participant S as Request service
    participant D as Record store
    A->>S: Submit request
    S->>D: Write validated record
    D-->>S: Commit confirmed
    S-->>A: Confirm result
```

## Sequence - partial failure

Show the point of failure, durable state, caller outcome and confirmed recovery. Do not add an unspecified retry.

```mermaid
sequenceDiagram
    actor A as Actor A
    participant S as Request service
    participant D as Record store
    A->>S: Submit request
    S->>D: Write validated record
    D-->>S: Commit confirmed
    S--xA: Reply lost
    A->>S: Request status
    S->>D: Read committed result
    D-->>S: Existing record
    S-->>A: Confirm original result
```

## State transitions

Use only supported triggers, guards and terminal states. Label how a failed transition affects durable state.

```mermaid
stateDiagram-v2
    [*] --> Received
    Received --> Rejected: validation failed
    Received --> Recorded: validation passed and commit confirmed
    Rejected --> [*]
    Recorded --> [*]
```

## Logical entity relationships

Confirm both ends, optionality and identifying behavior before adding an edge. If unknown, list the confirmed entities without that edge and cite the question beside the diagram.

```mermaid
erDiagram
    PARENT ||..o{ CHILD : contains
    PARENT {
        string identifier
    }
    CHILD {
        string identifier
    }
```

**Complete when:** The selected pattern reflects only supported facts, has one canonical location and a catalogue entry, and the required syntax, rendering, readability and meaning checks are evidenced for its revision.
