# Integration and design patterns

A short pattern list for [HLD §2.3 Architecture Guidance](06-solution-architecture.md). Use the Ingka terms first (EA-RULE-SADP-IPAPI): name each integration by its Ingka integration pattern and API style, and put technology (Kafka, GCP Pub/Sub, REST) in API Tech, never in the pattern name. Don't coin pattern names that compete with these. The Ingka pages define characteristics, not usage rules; the "use when" and "avoid when" lines are derived from those characteristics, so cite the Ingka page, not this list, as the authority.

## Ingka integration patterns

Source: Generic Software Integration Patterns (EARCH 197188362). Specializations are indented under their parent pattern.

| Pattern | Use when | Avoid when |
|---|---|---|
| Request-Reply | The consumer needs an answer to continue; small or moderate payloads | Bulk transfer, or the provider cannot be reachable when called |
| — Synchronous Request-Reply | A real-time answer is needed and the caller can block | Provider unavailability must be tolerated, or processing is long |
| — Deferred Request-Reply | Processing is long and a correlation mechanism is available | The caller needs the result immediately |
| Data Replication | One-way, provider-triggered, batch transfer of large volumes; not time-critical | The consumer needs current data on demand |
| — Data Mirroring | An exact copy with the same representation: disaster recovery, read replicas, failover | Provider and consumer models must evolve independently |
| Bulk Data Query | The consumer controls on-demand retrieval of large data through a query interface | The provider cannot expose a queryable interface |
| Messaging | One-way, reliable delivery to a single receiver | The caller needs a response, or many consumers need the data |
| — Publish-Subscribe (Pub-Sub) | Data changes are published to many subscribers | There is a single receiver, or the publisher needs a reply |
| Agentic Integration | Autonomous agents decide how, when and with whom to interact to reach a goal | A deterministic, fully auditable sequence is required |
| — Agent-to-Agent Integration | An agent invokes other agents or tools at runtime (for example MCP, A2A) | A predefined interaction sequence suffices |
| Conversational Integration | The contract is natural-language, multi-turn dialogue | A structured, deterministic contract is needed |
| UI Integration | Deep linking to another system's user interface, loosely coupled | Rich two-way data exchange is needed |
| — Modular Frontend Integration | Reusable frontend components exchange data within one technology framework | Provider and consumer cannot align on technology |
| — Single Page Application Integration | Deep linking to a web single page application, the least constrained UI option | Rich two-way interaction is needed |
| Media Streaming | Continuous video or voice over a streaming protocol | Discrete messages or data transfer |

## Ingka API styles

Source: API Classifications (EARCH 179074368), API Style Classification.

| API style | Use when | Avoid when |
|---|---|---|
| Web API | Synchronous request-response for operational capabilities (REST or query style) | Asynchronous distribution of events |
| Event API | Asynchronous, message-based integration through event topics | The consumer needs an immediate response |
| Data Access API | Structured data assets through database-native technology, for analytics or real-time consumption; Data Mesh rules apply | Transactional operations |
| Agentic API | Agent capabilities discovered and invoked through agentic protocols (MCP, A2A) | Consumers are not agents |

## Design patterns used at Ingka

| Pattern and source | Use when | Avoid when |
|---|---|---|
| Business API: core or experience (API Classifications, API Reusability) | A capability is reused across consumers; core is channel-independent, experience serves consistent UX across channels | One consumer only: use a single consumer API |
| Backend-For-Frontend API (API Reusability) | One frontend needs an optimised, simplified API | Several consumers need the same capability |
| Modular Frontend (User Interface Classifications) | UI capability is reused inside other applications | A standalone application is enough |
| Co-existence architecture (Solution Architecture Design checklist) | New software replaces existing systems market by market | A single cutover with no side-by-side running is approved |
| Fail fast, circuit breaker and retry with backoff (BYT 8.2) | Calls cross a failure boundary | Retries could duplicate effects without idempotency |
| Bounded autoscaling and elasticity (BYT 8.4, 8.5) | Load varies and limits must stay configurable | Capacity is fixed by contract or cost |
| Seamless upgrade and roll back to a stable version (BYT 9.1, 9.2) | Every production release | — |
