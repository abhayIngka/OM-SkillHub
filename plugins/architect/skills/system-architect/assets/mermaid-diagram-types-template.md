# Mermaid Diagram Patterns

> *Instruction to be removed: Reference library, not a project output; do not copy it into the project. Choose the Ingka view type in the [diagram catalogue](diagram-catalogue-template.md) first and apply the [view-type rules](../references/mermaid-lifecycle.md#3-maintain-one-editable-source). Each pattern names its Ingka family and variant and uses synthetic data only: replace every actor, system, technology, data and relationship with evidence and note gaps as Q-IDs beside the diagram. Every example ends with one `Legend:` line, which becomes the figure caption on publication. Register each source in the catalogue and validate its exact revision.*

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

Ingka: C4 Diagrams, 1 C4 System Context Diagram (Alt 1, C4 notation). Show actors, the system in scope and confirmed external systems, not its internals.

```mermaid
C4Context
    title System S - context
    Person(actor, "Actor A", "Submits a request")
    System(systemS, "System S", "Handles requests")
    System_Ext(external, "System X", "Provides a decision")
    Rel(actor, systemS, "Submits request", "HTTPS")
    Rel(systemS, external, "Requests decision", "HTTPS")
    UpdateRelStyle(actor, systemS, $offsetX="-40", $offsetY="-35")
```

Legend: person = user role; dark box = system in scope; grey box = external system; arrow = dependency labelled with the interaction and protocol.

## System Landscape

Ingka: C4 Diagrams, 2 C4 System Landscape Diagram (Alt 1). Alt 2 is the Solution Dependency diagram in Ingka notation; use the Software Data Flow pattern for it. Show a System Group as a labelled boundary.

```mermaid
C4Context
    title Solution scope Z - system landscape
    Person(actor, "Actor A")
    Boundary(group, "System Group G", "System Group") {
        System(systemS, "System S", "Order capability")
        System(systemT, "System T", "Payment capability")
    }
    System_Ext(systemX, "System X", "Stock capability")
    Rel(actor, systemS, "Places order")
    Rel(systemS, systemT, "Requests payment")
    Rel(systemS, systemX, "Checks stock")
    UpdateRelStyle(systemS, systemT, $offsetX="-52", $offsetY="-65")
```

Legend: dashed boundary = System Group (Ingka C4 extension); dark box = system in the solution scope; grey box = system outside the scope; arrow = capability dependency labelled with the capability.

## C4 Container (Level 2)

Ingka: C4 Diagrams, 3 C4 Container Diagram. Show logical application and data boundaries. Do not infer deployment instances from this view.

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
    UpdateRelStyle(api, store, $offsetX="-40", $offsetY="-40")
```

Legend: dashed boundary = system; box = container; cylinder = data store; grey box = external system; arrow = dependency with protocol.

## C4 Component (Level 3)

Supporting view for the LLD. Expand one significant container and show the interfaces crossing its boundary.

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
    UpdateRelStyle(handler, writer, $offsetX="-70", $offsetY="-65")
```

Legend: dashed boundary = container; box = component; cylinder = data store; grey box = external system; arrow = call with protocol.

## Code (Level 4)

Supporting view. Use only when a confirmed class or interface detail resolves a design question.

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

Legend: box = class or `<<interface>>`; `+` = public operation; arrow = dependency labelled with its purpose.

## C4 Dynamic

Supporting view in C4 notation (Alt 1) for Software Collaboration or Software Integration Collaboration. Mermaid numbers the interactions in statement order.

```mermaid
C4Dynamic
    title Use case UC1 - dynamic view
    Person(actor, "Actor A")
    Container(api, "Request service", "Web API")
    ContainerDb(store, "Record store", "Relational database")
    System_Ext(external, "System X")
    Rel(actor, api, "Submits request", "HTTPS")
    Rel(api, external, "Requests decision", "HTTPS")
    Rel(api, store, "Writes record", "SQL")
    UpdateRelStyle(actor, api, $offsetX="-40", $offsetY="-35")
```

Legend: person = user role; box = container; cylinder = data store; grey box = external system; numbered arrow = interaction step in use case order.

## Deployment

Supporting view. Map each runtime instance to its logical container, actual environment and known zone.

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
    UpdateRelStyle(apiInstance, storeInstance, $offsetX="-37", $offsetY="-40")
```

Legend: outer box = deployment node or network zone; box = deployed container instance; cylinder = deployed data store; arrow = runtime connection with protocol.

## C4-Style Flowchart (Fallback and Software Capability Dependency)

Ingka: Software Data Flow Relation, 4. Software Capability Dependency (C4 (UML) style notation). Also the fallback when native C4 is unsupported: keep the native view's level, boundaries and relationships, not both sources.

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

Legend: boundary = system; box = container or system; cylinder = data store; arrow = capability dependency with protocol.

## Business Workflow and Activity

Supporting view. Name the actor, decision, guard, successful outcome and exception. For migration or rollback, show checks and stop conditions.

```mermaid
flowchart TD
    A["Actor A"] -->|"Submits request"| B{"Input valid?"}
    B -->|"Yes"| C["Process request"]
    B -->|"No"| D["Return validation error"]
```

Legend: box = activity or actor; diamond = decision; labelled arrow = branch with its guard.

## Software Data Flow and Trust Boundary

Ingka: Software Data Flow Relation, 1 Software Data Flow (Alt 2, Ingka EA notation); also Software Integration, 1 Software Integration Dependency, with the API name and API style on each edge instead of the Data Concept. Use it for trust-boundary views.

```mermaid
flowchart LR
    actor["Actor A"]
    subgraph tb["Trust boundary: internal network"]
        systemS["System S"]
        systemT["System T"]
    end
    systemX["System X - external"]
    actor -->|"Order"| systemS
    systemS -->|"Order"| systemT
    systemX -->|"Stock Level"| systemS
```

Legend: box = system (official SMC name); boundary = trust boundary; arrow = data relation in the direction the data flows, labelled with its Data Concept.

## Software Data Flow - Extended

Ingka: Software Data Flow Relation, 2 Software Data Flow - Extended. Each Draw.IO layer becomes a derived diagram ID; this example combines the API design and runtime location layers of one base view.

```mermaid
flowchart LR
    systemS["System S"]
    api(["Order API - Web API"]):::api
    subgraph zoneEU["Runtime location: region EU"]
        systemT["System T"]
        store[("Order data")]:::persisted
    end
    systemS -->|"Order"| api
    api -->|"Order"| systemT
    systemT --- store
    classDef api fill:#dae8fc,stroke:#1f4e79
    classDef persisted fill:#eeeeee,stroke:#555555,stroke-dasharray:4 2
    classDef runtime-eu fill:#ffffff,stroke:#7030a0,stroke-width:2px
    class zoneEU runtime-eu
```

Legend: box = system; blue stadium (`api`) = API on the data dependency; dashed grey cylinder (`persisted`) = persisted data; purple boundary (`runtime-eu`) = runtime location; arrow = data relation labelled with its Data Concept.

## Software Collaboration and Integration Collaboration

Ingka: Software Data Flow Relation, 3 Software Collaboration (Use Case layer), and Software Integration, 2 Software Integration Collaboration. Reuse the base view's systems and number the steps for one use case; for Integration Collaboration name each step with the actual API.

```mermaid
flowchart LR
    actor["Actor A"]
    systemS["System S"]
    systemT["System T"]
    systemX["System X - external"]
    actor -->|"1. Order"| systemS
    systemS -->|"2. Stock Level request"| systemX
    systemX -->|"3. Stock Level"| systemS
    systemS -->|"4. Order"| systemT
```

Legend: box = system from the base view; numbered arrow = collaboration step for use case UC1, in order, labelled with the data or API exchanged.

## Customer Journey (Swimlanes)

Ingka: Software Data Flow Relation, 5. Software Data Dependency - Customer Journey, with the optional Swimlane layer for domain or ownership.

```mermaid
flowchart LR
    customer["Customer"]
    subgraph laneA["Swimlane: Domain A - team A"]
        app["Customer app"]
        systemS["System S"]
    end
    subgraph laneB["Swimlane: Domain B - team B"]
        systemT["System T"]
    end
    customer -->|"1. Selects delivery slot"| app
    app -->|"2. Delivery Slot"| systemS
    systemS -->|"3. Order"| systemT
```

Legend: swimlane = software domain and owning team; box = actor or system; numbered arrow = step of the customer-journey interaction, labelled with the action or Data Concept.

## Logical Component (EA Logical View)

Ingka: Logical Software Dependency, 1. Logical Component Capability Dependency. For 3. Logical Component Data Flow, label edges with Data Concepts or Logical Data Entities in the data-flow direction; for 2. Logical Component Collaboration Diagram, number the edges. Limitation: the EA Logical View colours sit inside the Draw.IO template `Digital-Template-LogicalSoftwareModelling` and could not be read, so the `logical` colours are placeholders to replace with that scheme.

```mermaid
flowchart LR
    subgraph aa1["Architecture Area AA 1"]
        lc1["Logical Component L1"]:::logical
        lc2["Logical Component L2"]:::logical
    end
    subgraph aa2["Architecture Area AA 2"]
        lc3["Logical Component L3"]:::logical
    end
    lc1 -->|"Capability C1"| lc2
    lc2 -->|"Capability C2"| lc3
    classDef logical fill:#fff2cc,stroke:#7f6000
```

Legend: boundary = Architecture Area; box (`logical`, placeholder colours) = logical component; arrow = capability dependency from the dependent component to the provider, labelled with the capability.

## AA Capability Dependency (System Cross Reference and Make or Buy Views)

Ingka: Architecture Area dependencies, 1 AA Logical Components - Software Capability Dependency (recommended) and 3 AA Capability Dependency. This is the derived Make or Buy view with the system cross reference; the base view shows the same components and edges without system names or `make`/`buy` classes. For the previous-standard 2 AA Logical Components - Data Flow Dependency, use data-flow edges.

```mermaid
flowchart LR
    subgraph aa1["AA 1"]
        lc1["Logical Component L1<br/>System S"]:::make
        lc2["Logical Component L2<br/>System T"]:::buy
    end
    subgraph aa2["AA 2"]
        lc3["Logical Component L3<br/>System X"]:::make
    end
    lc1 -->|"Logical Business API Group G1"| lc3
    lc2 -->|"Logical Business API Group G2"| lc3
    classDef make fill:#d9f2d9,stroke:#2e7d32
    classDef buy fill:#fff2cc,stroke:#b8860b
```

Legend: boundary = Architecture Area; box = AA logical component with its cross-referenced system on the second line; green (`make`) = make; amber (`buy`) = buy; arrow = capability dependency across AA boundaries, named by Logical Business API Group.

## AA Logical Business APIs

Ingka: Architecture Area dependencies, 3 AA Logical Business APIs, optionally with the implementing systems.

```mermaid
flowchart LR
    subgraph aa1["AA 1"]
        lc1["Logical Component L1"]
        dc1[("Data Concept D1")]
    end
    api1(["Logical Business API A1"]):::api
    api2(["Logical Business API A2"]):::api
    sysS["System S"]
    lc1 -->|"provides"| api1
    dc1 -->|"exposed by"| api2
    sysS -.->|"implements"| api1
    classDef api fill:#dae8fc,stroke:#1f4e79
```

Legend: boundary = Architecture Area; box = AA logical component or implementing system; cylinder = Data Concept; blue stadium (`api`) = Logical Business API; solid arrow = provides or exposes; dotted arrow = optional reference to the implementing system.

## Sequence - Normal Flow

Ingka: Software Data Flow Relation 6./7. Software Sequence, Logical Component Sequence and AA Sequence (PlantUML in Draw.IO; Mermaid is accepted for interaction views). Use the actual producer, consumer, operation and durable effect. Include the acknowledgement.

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

Legend: actor figure = user role; box = participant; solid arrow = request; dashed arrow = reply; top to bottom = time order.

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

Legend: as Sequence - Normal Flow; arrow ending in x = message lost.

## State Transitions

Supporting view. Use only supported triggers, guards and terminal states. Label how a failed transition affects durable state.

```mermaid
stateDiagram-v2
    [*] --> Received
    Received --> Rejected: validation failed
    Received --> Recorded: validation passed and commit confirmed
    Rejected --> [*]
    Recorded --> [*]
```

Legend: rounded box = state; filled circle = start or end; arrow = transition labelled with its trigger and guard.

## Logical Data Model (ER)

Supporting view. Confirm both ends, optionality and identifying behaviour before adding an edge. If unknown, list the confirmed entities without that edge and cite the question beside the diagram.

```mermaid
erDiagram
    direction LR
    PARENT ||..o{ CHILD : contains
    PARENT {
        string identifier
    }
    CHILD {
        string identifier
    }
```

Legend: box = entity with attributes; crow's-foot ends = cardinality (`||` exactly one, `o{` zero or more); dotted line = non-identifying relationship.
