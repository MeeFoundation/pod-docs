# The engine's clients: versions, grants and materialization

> Proofread by Max. Changes made by Claude on 2026-12-29 await proofread.

## Why

The reviews of 2026-12-18 and 2026-12-22 changed what the graph query engine does for its clients ([ADR-0019](../../specs/architecture/adr/0019-pods-read-through-a-graph-query-engine.md), DR-2 and DR-3; [ADR-0020](../../specs/architecture/adr/0020-pod-tools-write-replace-and-remove-their-own-graph-data.md), DR-3). The engine as built doesn't do it: it calls no client, registers no version and holds no grant. A written review of ADR-0020 also found that a partly written key keeps its revision, so catch-up never writes it again.

## What Changes

- A registration carries a version. Registering another version of a kind is refused until the old one has left.
- A client reaches the graph through a `Client` held to the partitions it was granted: it reads, writes its own zones and announces events only there. It can be limited to one of them, and a materialization gets it limited to the partition of its events.
- A client registers a materialization for event types. An event delivered to the engine calls every materialization registered for its type.
- A key written only in part keeps no revision.
- The engine runs one materialization at a time for each client and partition; the calls that wait share the next run, and a materialization delivers no event.
- A write is checked against the grant and the registration under the write lock.
- A search by meaning names an index, goes through a handle and returns only entries of the partitions that handle reads, so a client can search within pods it names ([ADR-0029](../../specs/architecture/adr/0029-a-search-by-meaning-returns-only-what-its-reader-may-read.md)).
- Clearing and unregistering a client takes out the kinds registered under it too, such as `info:subjects` under `info`.
- Removing a partition takes its entries out of every vector index too, open or not, so one call takes a pod out of the graph and the indexes.
- The pod-tools follow: they declare a version and their own types, are materialized by the engine, and count records written by a newer version instead of dropping them silently.

## Capabilities

### Modified Capabilities

- `components/mee-pdn/graph-query-engine/materialization-interface`: versions, materializations, events, the partly written key, grants, clearing up.
- `components/mee-pdn/graph-query-engine/queries`: a client's handle is held to its grant.
- `components/mee-pdn/graph-query-engine/storage`: registering again changes nothing for the same version and ontology.
- `components/mee-pdn/graph-query-engine/vector-index`: a search reaches only the partitions of its reader.

The pod-tools' own capabilities are changed in the open change `pod-tools`.

## Not in this change

- The data access layer (ADR-0022), which is the maintainer's to build. The change `pod-tools` has a stand-in for it.
- A store for private records (ADR-0020, DR-1, open).
- A time-ordered index, agreed on 2026-12-18. LadybugDB's secondary index answers exact matches only, so it can't serve a page read newest first.

## Impact

- **pod-engine**: `crates/graph-query-engine` and `crates/pod-tools`.
- **pod-agent**: registers versions for its tools and takes over on a change of one.
