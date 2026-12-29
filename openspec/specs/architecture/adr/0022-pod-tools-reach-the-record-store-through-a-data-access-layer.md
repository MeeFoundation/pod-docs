---
status: proposed
date: 2026-12-22
---
# Pod-tools reach the record store through a data access layer

> proofread by Max. Changes made by Claude on 2026-12-29 await proofread.

This ADR records what the data access layer should be: wishes about an ideal layer, as agreed in the review of ADR-0019 and ADR-0020 on 2026-12-18. How the layer is built is left to pod-engine's maintainer.

## Context and Problem Statement

A pod-tool keeps its content as [data records](../language/data-record.md) in the pod's record store, which syncs among the pod's members ([ADR-0020](0020-pod-tools-write-replace-and-remove-their-own-graph-data.md)). A pod-tool that writes keys and values into the record store itself gets no space of its own there, so it reads every record of the pod to find its own, and the records grow with every change.

Writing to the record store isn't a plain key-value write. The identity layer proposed in [ADR-0017](0017-keri-identity-layer.md) gives every record metadata for the hash chain of the device that wrote it, and makes deleting a record leave a tombstone: its content goes and its metadata stays (DR-17). A pod-tool can't manage the hash chain, and shouldn't have to. Every record also costs that metadata, however small its content. One record per chat message would make the store grow far faster than the chat.

How should a pod-tool put its data into the record store?

## Decision Drivers

* No pod-tool handles the hash chain, the metadata or tombstones, so they stay correct whichever pod-tool writes.
* The record store stays small: small items don't each pay for a record's metadata, and text is compressed.
* A pod-tool decides how its data is laid out, because it knows its data.
* Deleting one item, such as one chat message, stays a single request, even when the item is stored inside a larger piece.
* The layer belongs between a pod-tool and the record store. It isn't part of the graph query engine, which knows nothing about the record store ([ADR-0019](0019-pods-read-through-a-graph-query-engine.md), DR-2).

## Considered Options

* A pod-tool writes keys and values straight into the record store.
* A data access layer with generic types only. A pod-tool with complex needs, such as batching chat messages, prepares its data above the layer.
* A data access layer with generic types, plus types of its own for pod-tools with complex needs, such as a chat archive.

## Decision Outcome

Chosen option: "A data access layer with generic types, plus types of its own for pod-tools with complex needs", because batching, compression and deletion are then written once, also for pod-tools whose data needs batching, and small items don't each pay for a record's metadata.

What the layer should be:

* **No pod-tool writes the record store directly.** A pod-tool hands its data to the data access layer, in the layer's terms, and the layer decides how the data is stored. A pod-tool never chooses the record store's keys or values.
* **The layer decides how a pod-tool's data becomes records.** It writes the version of the pod-tool into the record's content ([ADR-0020](0020-pod-tools-write-replace-and-remove-their-own-graph-data.md), DR-4), compresses what is worth compressing, and asks the runtime to delete a record. The hash chain, the signatures and the tombstones belong to pod-engine's runtime, below the layer. A device has one chain per pod, and that chain holds membership acts as well as data records ([ADR-0017](0017-keri-identity-layer.md), DR-17 and DR-39), so a single writer numbers both.
* **The pod-tool decides the layout.** It decides how its data is split into pieces and what each piece holds, using the layer's types.
* **The layer offers a set of types.** Text, which the layer compresses. Binary, which it stores exactly as given, because data such as video is already compressed. Further types are still to be chosen. Data that fits no type can't be stored as it is; the pod-tool converts it to one of the types first.
* **Small items go in larger pieces.** One record per small item, such as a chat message, isn't allowed, because the record's metadata would cost more than the item.
* **Pod-tools with complex needs get a type of their own.** For chat, the layer offers a chat archive: messages kept in compressed batches, with an index of the messages each batch holds and whether each is still there. Deleting a message is still one request to the layer. The layer marks the message deleted in the index and no longer returns it. For now, a batch that holds several writers' messages belongs to the pod's owner.
* **Deletion is a tombstone.** Content goes and metadata stays, as for every record (ADR-0017, DR-17).
* **The graph query engine doesn't use the layer.** The layer sits between a pod-tool and the record store, and nothing in the engine depends on it.

**Example:** Alice deletes the message "Ginger had her pill" in her pod's chat. The chat pod-tool asks the data access layer to delete that message. The message is one of 200 in a compressed batch, and the layer marks it deleted in the batch's index. From then on the layer leaves the message out whenever the batch is read, so it doesn't reach the graph and no reader sees it.

### Consequences

* Good, because batching, compression and deletion are written once, not by every pod-tool.
* Good, because a pod-tool works in terms of its own data, not of the record store's keys and metadata.
* Good, because the record store doesn't grow by a record's metadata for every small item, and text takes less space.
* Bad, because each pod-tool with complex needs adds a type to the layer, so the layer carries code specific to some pod-tools.
* Bad, because a pod-tool whose data fits no type has to convert it, and may lose compression it would get as text.

## Validation

The decision holds when no pod-tool writes the record store's keys, values, hash chain or tombstones itself, the layer writes no hash chain and no tombstone, every pod-tool's data goes through one of the layer's types, and an item deleted from inside a batch is no longer returned by the layer.

## Pros and Cons of the Options

### A pod-tool writes keys and values straight into the record store

* Good, because a pod-tool controls its data fully, with no layer in between.
* Bad, because every record costs its metadata, so a pod-tool that writes one record for each small item fills the store.
* Bad, because a pod-tool reads every record of the pod to find its own.
* Bad, because every pod-tool that needs batches implements them again.
* Bad, because the record store's representation becomes every pod-tool's concern, so changing it changes every pod-tool.

### Generic types only, with complex pod-tools preparing their data above the layer

* Good, because the layer stays general and knows nothing about any pod-tool.
* Bad, because a pod-tool that batches its data also has to handle deleting one item from a batch, which brings the record store's concerns back into the pod-tool.

### Generic types plus types for pod-tools with complex needs

* Good, because batching, and deleting from inside a batch, are handled once, in the layer.
* Bad, because the layer carries code specific to some pod-tools.

## More Information

This record says what the layer should be like, not how to build it. Until it is built, `crates/pod-tools` has a stand-in that passes each call to the record store in today's layout, so the pod-tools already reach their data through a layer.

### Open questions

* **Further types.** Which types the layer offers beyond text and binary is still to be chosen, from what pod-tools need.
* **Where chat's type belongs.** Chat is provided once, by pod-engine, and the review suggested it could have its own way into the record store instead of a type in this layer. Which of the two it gets is open.
* **Writers of a batch.** A batch of several writers' messages belongs to the pod's owner for now. Which record names each message's writer, and whose batch it is where a pod has several owners, are open.
  * **Example:** Alice owns the pod "Family", and a batch holds 120 messages of Bob's and 80 of Carol's. The batch is Alice's record.
* **Removing a deleted message's content.** A tombstone removes a record's content. A message deleted inside a batch is only marked in the index, and its content stays in the batch until the batch is rewritten. When the content has to go is open.
* **Keeping each pod-tool to its own records.** Today nothing in the record store separates one pod-tool's records from another's. Whether the layer keeps each pod-tool to its own records is open.

The record store doesn't delete anything yet.
