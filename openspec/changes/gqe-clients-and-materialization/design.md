# Design

> **Created by Claude, awaiting proofread.** Not reviewed by a human - do not submit or circulate as approved.

## D1: The app keeps the `Graph`; a client gets a `Client`

The application opens the graph and holds it. It grants a client partitions by name (`Graph::grant`) and hands it `Graph::client(name)`. A `Client` reads through handles held to the grant, writes the zones of its own name (`info`, and `info:subjects`), and announces events about its granted partitions. Grants live in memory: the app grants at start, and a graph opened again grants nothing until it does.

The grant is checked on every query, so a revocation reaches handles already made.

**Alternative:** fix a handle's partitions when it is made, as today. Rejected: whoever holds the `Graph` then decides access in as many places as there are readers (ADR-0019, DR-3).

The application's own `Graph::handle` stays: the app is the one that grants.

## D2: A materialization is code a client registers

`Graph::register_materializer(kind, event_types, materializer)` keeps it in memory. `Graph::deliver(events)` calls, for each partition named, every materializer registered for one of the events' types, with the `Client` of its kind. An error of one does not stop the others. The engine starts no thread and owns no queue: it dispatches inside the caller's call, so it needs no async runtime.

A producer is whoever calls `deliver`: the record store's adapter when records arrive, or a client after a write of its own.

**Alternative:** the pod-tool calls its own catch-up, as today. Rejected by the review of 2026-12-22: the component responsible for materialization has to be visible.

## D3: The version is part of the registration

The same version with the same ontology is a restart and changes nothing. Anything else is refused while the kind is registered, so an ontology never changes under the data it describes. The app takes the old version out with `clear_and_unregister` and registers the new one.

## D4: A partly written key keeps no revision

Catch-up compares revisions, so a key without one is written again at the next start. A node that can never fit costs one attempt per catch-up.
