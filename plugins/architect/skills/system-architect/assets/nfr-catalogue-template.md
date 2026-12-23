# NFR catalogue - {{system or journey}}

- **Version:** {{catalogue revision}}. **Status:** {{document status}}.
- **Sources:** {{PRD IDs, agreements, baseline reports, environment and revisions}}.
- **Applicability:** {{address performance, availability, recovery, scalability, consistency, privacy, retention, accessibility, observability and cost; justify exclusions}}.
- **Operating envelope:** {{normal and peak volume, growth and payload sizes with sources; link missing inputs to Q-IDs}}.

## Scenarios

Use one ID per independently verifiable outcome. Include the relevant load or population. Separate latency percentiles, availability windows, recovery time (RTO) and data loss (RPO) objectives.

| NFR ID | Attribute and scenario | Metric and unit | Load / population | Measurement window | Verification method and pass rule |
|---|---|---|---|---|---|
| {{ID}} | {{stimulus, environment and response}} | {{statistic, unit and measurement boundary}} | {{volume, concurrency or sample}} | {{duration and aggregation}} | {{data source, procedure and threshold comparison}} |

## Limits and evidence

Only record proposals already supported by a cited source. Do not derive a target from a measurement or fill an unknown limit with an example value.

| NFR ID | Observed baseline and conditions | Required limit and authority | Sourced proposal, if any | Critical or recovery path | Component / data store | Trace and verification gap |
|---|---|---|---|---|---|---|
| {{ID}} | {{value, unit, source and window or Q-ID}} | {{comparator, value, unit and agreement or Q-ID}} | {{proposal citation, not agreement}} | {{diagram ID, revision and step}} | {{confirmed affected elements}} | {{check ID and remaining proof}} |

Example gap: `NFR-2: latency for the confirmed submission path. Target: Unknown (Q-003). Measurement window: Unknown (Q-004). Sizing and pass/fail threshold blocked.`

- **Trade-offs:** {{competing IDs, evidence, impact and decision needed}}.
- **Source assumptions:** {{unverified workload claims and Q-IDs}}.
- **Unresolved questions:** {{register links, limit requiring agreement, evidence needed and blocked decisions}}.
- **Review history:** {{revision, reviewer and which targets, if any, were agreed, with source}}.
- **Resume:** {{next measurement or decision}}.

**Complete when:** Every applicable attribute maps to a flow and measurement definition or a named gap. Measured, agreed and proposed values remain distinct. A missing target still blocks dependent decisions.
