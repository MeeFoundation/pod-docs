---
status: proposed
date: 2026-12-29
---
# A search by meaning returns only what its reader may read

> **Created by Claude, awaiting proofread.** Not reviewed by a human - do not submit or circulate as approved.

## Context and Problem Statement

Alice asks for her notes about "flea treatment". The note she means says "Ginger got the anti-parasite drops on Monday", so a search for the words misses it. A search by meaning finds it, by comparing a vector made from the question with a vector made from each text.

A [pod-tool](../language/pod-tool.md) and the assistant need this search too, and each may read only the partitions it was granted ([ADR-0019](0019-pods-read-through-a-graph-query-engine.md), DR-3). One index holds texts of many partitions, so the text nearest to a question can be one the client may not read.

How does a client search pod data by meaning and get back only what it may read?

## Decision Drivers

* A pod's data reaches only a party entitled to it.
* One grant covers queries and searches, and is applied in one place.
* A client with a narrow grant still gets as many results as it asks for, where it may read that many texts.
* No code outside the graph query engine reaches the graph database or an index (ADR-0019, DR-1).

## Considered Options

* Each client keeps a vector index of its own.
* The engine keeps the indexes and returns matches from all of them, and the client drops what it may not read.
* The engine keeps the indexes and applies the reader's grant inside each search.

## Decision Outcome

Chosen option: "The engine keeps the indexes and applies the reader's grant inside each search", because a client never receives a text it may not read, and no client filters anything.

* **The engine provides search by meaning.** It keeps indexes of texts with their vectors and returns the texts nearest to a given vector. It makes no vectors. Each text in an index names the partition it is from.
* **A search is a read.** A client searches under the same grant as it queries, as the grant stands when the search runs.
* **A client chooses where to search.** A client granted several pods can search within exactly the ones it names, from one of them to all. Naming a partition outside the grant fails with a permission error.
* **No client reaches the index or the database.** A client asks the engine to search an index by its name, and the engine applies the grant itself.
* **The grant is applied before the nearest texts are picked.** The engine picks them among the texts the client may read, so a text outside the grant takes no place in the result.
* **A type says whether its data is searched by meaning.** A pod-tool declares for each type it writes whether it is embeddable. Data of an embeddable type gets a vector, which goes into the index under the partition of its text. To keep a text out of search by meaning, a pod-tool or the assistant writes it under a type that isn't embeddable. Queries still reach it.
* **Vectors are shared within a pod.** The texts of every pod-tool of a pod are searched together, and the vectors of one pod are kept apart from another's. Vectors are [private records](../language/private-record.md), synced only between the member's own devices ([ADR-0020](0020-pod-tools-write-replace-and-remove-their-own-graph-data.md)). No pod-tool computes them.

**Example:** Alice grants her assistant 5 of her 10 pods. "Taxes" is not among them, and it holds the text closest to the assistant's question. The assistant asks for the 3 nearest texts and gets the 3 nearest from its 5 pods. It can ask again within "Ginger" alone, or within "Ginger" and "Rio", two of the 5. A search naming "Taxes" fails with a permission error.

### Consequences

* Good, because a new kind of client needs no filtering code.
* Good, because a grant taken back applies to the next search, with no index rebuilt.
* Bad, because the engine filters while it searches, and how long that takes depends on how much of an index the client may read.
* Bad, because the engine takes a text's partition from whoever added it to the index. A wrong partition shows the text to the wrong readers.

### Validation

The decision holds when a client's search returns no text from a partition outside its grant, also where such a text is the nearest, a search naming such a partition fails with a permission error, and a search naming some of the granted partitions returns texts of those alone.

## Pros and Cons of the Options

### Each client keeps a vector index of its own

* Good, because a client's index holds only what the client was given.
* Bad, because every client stores its own copy of the same vectors.
* Bad, because a grant taken back holds only if the client removes its copies.

### The engine returns matches from everything, and the client filters

* Good, because the engine's search stays simple.
* Bad, because the client receives what it may not read, and an assistant can send it to a model outside the device.
* Bad, because dropping matches leaves fewer results than asked for, sometimes none.

### The engine applies the reader's grant inside each search

* Good, because access is decided where it is decided for queries.
* Bad, because the search is harder to make fast.

## More Information

* **Open: what computes the vectors.** A utility pod-tool that the member never sees is one candidate.
