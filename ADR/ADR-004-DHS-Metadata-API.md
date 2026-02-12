# Architectural Decision Record 005: DHS Metadata API 

## Status
**Proposed** | <s>Accepted</s> | <s>Deprecated</s> | <s>Superseded by [ADR-XXX]</s>]

## Last Updated
2025-05-15

## Context

To give users (Research and Meteorological Support - RD/MS) a clear and responsive view of their massive data holdings within ECFS and MARS, we need a solution that scales beyond client-side processing. 

Current metadata exports (audits) from these subsystems are frequently in the multi-gigabyte range (representing 100M+ objects). Processing these client-side leads to memory exhaustion and unresponsive UIs.

- **Constraints**: 
    - JavaScript memory heap limits (typically ~2-4GB in modern browsers) are insufficient for 100GB+ listings.
    - JSON parsing is a blocking operation on the main thread.
    - User expectation for sub-second navigation to make the tooling effective and used.
- **Background**: ECFS and MARS generate large, flat metadata dumps. This data is static at the point of audit but requires heavy recursive aggregation (calculating directory sizes by summing all nested children).
- **ECMWF Considerations**: High operational reliance on storage visibility for capacity planning. Data volumes are growing at an exponential rate, making old "small audit" patterns obsolete.

### Options Considered

1. **Client-Side Stream Processing (Web Workers)**:
    - *Description*: Parse chunks of the listing in background threads and build the tree in memory.
    - *Pros*: No server infra required.
    - *Cons*: Still limited by total RAM; complex to implement recursive aggregations across chunks.

2. **Backend Relational Database (SQL)**:
    - *Description*: Import listings into Postgres/MySQL / Use existing ECFS Postgres
    - *Pros*: Familiar technology; good for filtering.
    - *Cons*: Recursive path queries (`WITH RECURSIVE`) are computationally expensive on large tables for every UI click.

3. **Indexing Engine + Pre-Calculated Summary Cache (Elasticsearch/OpenSearch)**:
    - *Description*: Ingest audits into a document store. Perform a post-ingest pass to propagate file sizes up the path hierarchy to parent directory nodes.
    - *Pros*: O(1) or O(log n) lookups for directory summaries; high-performance glob/pattern matching; scales horizontally.
    - *Cons*: Requires infrastructure for the indexing cluster and an ingestion worker pipeline.

4. **Leverage MARS + ECFS Server state/information ***
    - *Description*: MARS/ECFS Servers have much of this information available to them.
    - *Pros*: No additional data store required / single source of truth. Managed with the service.
    - *Cons*: Requires changes to the MARS/ECFS server-side to enable such functionality. These are slow to change systems with highly contended resources.

### Analysis

Option 3 (of 1-3) is the only viable path for petabyte-scale. While Option 1 works for "small" user home directories, it fails for institutional volumes like `rd`. Option 3 allows the frontend to remain stateless, requesting only the "immediate branch" metadata required for the current view.
Option 4 is the preferable approach for long-term support

Trade-offs:
- **Complexity**: Moving from a "File -> Browser" model to an "Audit -> Ingest -> API -> Browser" model.
- **Latency**: Ingestion might take minutes, but once indexed, navigation is near-instant.
- 

## Decision

We will develop a **RESTful Metadata Analytics API** that fronts a specialized indexing engine. 

- The service will provide endpoints for `browse`, `search`, and `growth_timeline`.
- Directory summaries (total size, total count) MUST be pre-calculated or cached to allow view to render without traversing the entire filesystem depth in real-time.
- The system will support asynchronous ingestion of MARS and ECFS listing formats.

### Related Decisions

- **ADR-002 (Future)**: Choice of Ingestion Language (Go/Python) for high-throughput parsing.
- Supersedes the initial pattern of client-side JSON parsing for files larger than 50MB.

## Consequences

- **Positive**: 
    - Support for O~TB filesystem metadata.
    - Sub-second UI responsiveness regardless of filesystem depth.
    - Persistent "Shared Audits" where multiple users/applications can view the same indexed data.
- **Negative**: 
    - Increased cost/delopment time to support the provision of metadata & indexes.
    - Need for a lifecycle policy for indexed audits (e.g., auto-delete index after 30 days).
- **Risk**: 
    - Potential data drift if the audit file is stale compared to live storage (must be clearly communicated).

## References

- [APIspec-proposal.md](./APIspec-proposal.md)
- [Architecture.md](./Architecture.md)

## Authors

- Data Steward
