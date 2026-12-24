# Mermaid Diagram Patterns

> *Instruction to be removed: Reference library, not a project output; do not copy it into the project. Choose the Ingka view type in the diagram catalogue first, then one pattern per confirmed need. These are synthetic syntax examples, not project facts, approved designs or verified renders. Replace all sample actors, technologies, protocols, data, relationships and behaviour with evidence. Omit unsupported elements and note gaps as Q-IDs beside the diagram. Use official SMC system names and add a legend where notation is not obvious. Keep each source in one fenced block or the body alone in a .mmd file, register it in the diagram catalogue (ID, title, view type, designation, location, revision, status, sources, Q-IDs and review history) and apply the Mermaid lifecycle to the exact edited source. Completion check: the pattern reflects only supported facts, has one canonical location and a catalogue entry, and syntax, rendering, readability and meaning checks are evidenced for its revision.*

## Integration Scenario Documentation

> *Instruction to be removed: Ingka solution design policy (EA-RULE-SADP-SINT) documents each integration scenario with one or more sequence diagrams plus this use case description. Solution sequences use capability names; integration sequences use the actual API or UI names.*

| Section | Content |
|---|---|
| Use case name | {{UC ID and name}} |
| Purpose | {{business outcome}} |
| Actors | {{users and SMC systems}} |
| Pre-conditions | {{required state}} |
| Triggers | {{event or action that starts the scenario}} |
| Normal flow | {{numbered steps; sequence diagram ID and revision}} |
| Alternative flows | {{failure and exception paths; sequence diagram ID and revision}} |
| Business rules | {{rules and source}} |
| Non-functional requirements | {{NFR IDs}} |
| Open issues | {{Q-IDs}} |

## C4 System Context (Level 1)

Show actors, the system in scope and confirmed external systems, not its internals. For a System Landscape, place several in-scope systems and their capability dependencies.

```mermaid
C4Context
    title System S - context
    Person(actor, "Actor A", "Submits a request")
    System(systemS, "System S", "Handles requests")
    System_Ext(external, "System X", "Provides a decision")
    Rel(actor, systemS, "Submits request", "HTTPS")
    Rel(systemS, external, "Requests decision", "HTTPS")
```

## C4 Container (Level 2)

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

## C4 Component (Level 3)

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

## Code (Level 4)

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

## Deployment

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

## C4-Style Flowchart (Fallback and Logical Component Dependency)

Use when native C4 is unsupported and the approved endpoint supports flowcharts, preserving the native view's level, boundaries and relationships, not both source variants. Also use it for Logical Component Dependency views, labelled with AALM component names.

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

## Business Workflow and Activity

Name the actor, decision, guard, successful outcome and exception. For migration or rollback, show checks and stop conditions.

```mermaid
flowchart TD
    A["Actor A"] -->|"Submits request"| B{"Input valid?"}
    B -->|"Yes"| C["Process request"]
    B -->|"No"| D["Return validation error"]
```

## Software Data Flow and Trust Boundary

Use for Software Data Flow and Software Integration views. Label control locations, data concepts, transformations, direction, API names and known protocols. Do not include record values.

```mermaid
flowchart LR
    A["Actor A"] -->|"Request - HTTPS"| B
    subgraph S["Service trust boundary"]
        B["Authorize request"] -->|"Permitted fields"| C["Map input to record"]
    end
    C -->|"Validated record - SQL"| D[("Record store")]
```

## Sequence - Normal Flow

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

## Sequence - Alternative Flow (Partial Failure)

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

## State Transitions

Use only supported triggers, guards and terminal states. Label how a failed transition affects durable state.

```mermaid
stateDiagram-v2
    [*] --> Received
    Received --> Rejected: validation failed
    Received --> Recorded: validation passed and commit confirmed
    Rejected --> [*]
    Recorded --> [*]
```

## Logical Data Model (ER)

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
