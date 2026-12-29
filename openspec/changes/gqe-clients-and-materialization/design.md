# Design

> Proofread by Max. Changes made by Claude on 2026-12-29 await proofread.

## D1: The app keeps the `Graph`; a client gets a `Client`

The application opens the graph and holds it. It grants a client partitions by name (`Graph::grant`) and hands it `Graph::client(name)`. A `Client` reads through handles held to the grant, writes the zones of its own name (`info`, and `info:subjects`), and announces events about its granted partitions. Grants live in memory: the app grants at start, and a graph opened again grants nothing until it does. The grant is checked on every query, so a revocation reaches handles already made, and again under the write lock, so no write of the client lands after a revocation returns. The application's own `Graph::handle` reads what it names: the app is the one that grants.

**Example:** the app grants chat the pod "Ginger", chat takes a handle on it, and the app revokes the grant.

| step | chat gets |
|---|---|
| reads through the handle | the messages of "Ginger" |
| writes into "Travel" | a permission error |
| reads through the same handle after the revocation | a permission error |

**Rejected alternatives:**

- A handle whose partitions are fixed when it is made.
  - **Cons:** whoever holds the `Graph` then decides access in as many places as there are readers (ADR-0019, DR-3).

## D2: A materialization is code a client registers

`Graph::register_materializer(kind, event_types, materializer)` keeps it in memory. `Graph::deliver(events)` calls, for each partition named, every materializer registered for one of the events' types, with the `Client` of its kind. An error of one does not stop the others. One materialization of a client runs in a partition at a time, under a lock the engine keeps for each pair, and the calls that wait for it share the next run. A materialization delivers no event. The engine starts no thread and owns no queue: it dispatches inside the caller's call, so it needs no async runtime.

A producer is whoever calls `deliver`: the record store's adapter when records arrive, or a client after a write of its own.

**Example:** Bob's note reaches Alice's phone while her own message is being materialized.

| delivered | engine |
|---|---|
| `chat-changed` for "Ginger", after Alice sends | calls chat for "Ginger" |
| `records-changed` for "Ginger", while that runs | calls notes and Info at once, and chat after its first run returns |

**Rejected alternatives:**

- The pod-tool calls its own catch-up.
  - **Cons:** the component responsible for materialization is not visible (review of 2026-12-22).
- Leaving the order of runs to whoever delivers.
  - **Cons:** a run that read the records earlier can write after a later one, and take out what the later one wrote.
- A run for every delivery, each waiting its turn.
  - **Cons:** a host that delivers every second queues runs faster than a phone with a long chat finishes them.

## D3: The version is part of the registration

The same version with the same ontology is a restart and changes nothing. Anything else is refused while the kind is registered, so an ontology never changes under the data it describes. The app takes the old version out with `clear_and_unregister`, which takes the kinds under it too, and registers the new one.

**Example:** an update brings Info 1.1 where the graph holds Info 1.0.

| step | the graph |
|---|---|
| Info 1.1 registers | refuses, naming 1.0 |
| the app calls `clear_and_unregister("info")` | holds nothing of `info` or `info:subjects` |
| Info 1.1 registers and materializes | holds the claims under 1.1 |

**Rejected alternatives:**

- A registration that replaces the ontology and keeps the zones.
  - **Cons:** the data then sits under an ontology that may not describe it, and nothing checks.

## D4: A partly written key keeps no revision

Catch-up compares revisions, so a key without one is written again at the next start. A node that can never fit costs one attempt per catch-up.

**Example:** notes writes `n1` at revision 4 with one node that fits and one of a type it did not declare. `n1` holds the fitting node with no revision, and the next catch-up writes it again.

**Rejected alternatives:**

- Keeping the revision and reporting what was left out.
  - **Cons:** catch-up then never writes the key again.
