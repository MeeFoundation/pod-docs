---
status: proposed
date: 2026-12-21
---
# The graph query engine: how pods read pod data, how updates reach the graph, and who reads which partitions

> **Created by Claude, awaiting proofread.** Not reviewed by a human - do not submit or circulate as approved.

This ADR holds three decision records about one component, the graph query engine. They were reviewed together on 2026-12-18 and depend on each other, so they share one document instead of three; each keeps the template's parts. DR-1 is the decision this ADR first recorded. DR-2 and DR-3 settle what DR-1 left to wording that could be read two ways: how updates reach the graph, and how the engine keeps each reader to its partitions.

## DR-1: Pods read pod data through a graph query engine

### Context and Problem Statement

A pod's data is written as records into the pod's record store, and the record store is what syncs among the pod's members. Each [pod-tool](../language/pod-tool.md), an application unit that keeps one kind of pod content, writes its own records and keeps its own internal state.

Reading that data takes more than looking records up. A pod's screen (conceptually, if we talk about a graphic UI layout and design) shows one pod-tool's data a page at a time, newest first. A search in the app finds a word in the data of several pod-tools at once.

That graph is derived from the records. Each device builds its own from the records it holds, so the same records give the same graph on every member's device, and a graph that is lost is built again from them. One graph on a device (per 1 person or 1 user) holds every pod its person is in. Both properties break if readers reach the graph database themselves. A reader that writes into the graph creates data no other device has and the next rebuild loses. And every reader depends on the database's schema and query language, so a change to either touches all of them.

How do pods query pod data as a graph without reaching the graph itself?

### Decision Drivers

* A pod's data reaches only a party entitled to it: a pod's screens and pod-tools read that pod alone.
* The record store is the only thing that syncs. The graph on each device follows from the records, and nothing else writes it.
* One query reaches the data of several pod-tools.
* A pod-tool decides which of its state is reflected in the graph and how, and may keep some of it out. A pod-tool added later reaches every reader this way, with no reader changed.
* The engine depends on no pod-tool. Pod-tools use the engine's interface, and the record store and the engine work with no pod-tool present.
* No code outside the engine reaches the graph database, for any purpose, search by meaning included, so none depends on its schema or query language.

### Considered Options

* A graph query engine between the readers and the graph.
* Readers query the graph database directly.
* Each pod-tool answers queries over its own records, with no shared graph.
* The graph syncs among the pod's members, and each reader queries its copy.

### Decision Outcome

Chosen option: "A graph query engine between the readers and the graph", because it is one place that keeps the graph derived from the records and every read within the partitions its reader was granted, and it answers a query across pod-tools and pods as one query.

The graph query engine is the only way to the graph database:

* **It provides an interface for pod-tools to reflect their internal state as graph representations that conform to their ontology.** Which state is reflected, and as what, is the pod-tool's to decide; the engine holds only what is materialized through the interface and never reaches into a pod-tool's state on its own. How an update gets there is DR-2.
* **It depends on no pod-tool.** Pod-tools are consumers of that interface, not parts of the engine. The record store and the engine work with no pod-tool present, and a pod-tool is added or removed with no change to the engine.
* **It keeps data apart in partitions,** and keeps every reader to the partitions it was granted. In the app a partition holds one pod's data; the engine gives a partition no other meaning. How the engine enforces the grant is DR-3.
* **It answers queries.** It finds, counts and pages through the data by type, field, subject, pod-tool and partition, and reads the types the data is typed by.
* **It searches by meaning.** It keeps indexes of texts with their vectors, and finds the texts nearest to a vector. It makes no vectors itself. Vectors are shared by every pod-tool of a pod and kept apart between pods, and they are synced across the member's own devices so that a new device does not compute them again. Computing them is not a pod-tool's job today; whether it becomes a utility pod-tool that the member never sees is for later.
* **It writes no records.** Every update reaches the graph through the record store first (DR-2).
* **It owns the graph database.** No code outside the engine opens the database or uses its query language; every use of the database is one of the engine's interfaces.

**Example:** Alice opens a list in her pod "Ginger" whose pod-tool holds 50 entries, some written by Bob on his laptop. Bob's entries reached her phone through the record store and were materialized into her graph as they arrived. Her screen asks the engine for that pod-tool's newest 20, and gets "entry 49" down to "entry 30" and a total of 50. Bob's phone, asking the same of its own engine, gets the same page from the same records.

### Consequences

* Good, because the record store stays the only thing that syncs, and a device's graph can be built again from it at any time.
* Good, because which partitions a read reaches is decided in one place, for every reader.
* Good, because a query across pod-tools or across pods is one query.
* Good, because the graph database and its schema can change behind the engine with no reader changed.
* Bad, because data reaches the graph shortly after it reaches the record store, not at once: an artifact one pod-tool produces is readable by another through the engine some milliseconds later, and a large backlog over a longer time. How a screen hides that delay, as with optimistic updates, is the UI's design, not the engine's.
* Neutral, because a pod-tool's state is readable only as far as it is materialized through the engine's interface. Pod-tools offer no other way to read their state, so what a pod-tool keeps out of the graph no other reader reaches.
* Neutral, as this ADR establishes no means to ensure the data race conditions, such as "data is written to the graph but not yet synced to other Alice's devices" - this remains unresolved as out-of-scope for this ADR.

### Validation

The decision holds when no code reaches the graph database except through the engine, vector search included, a graph built again from the same records reads the same, and the record store and the engine build and answer queries with no pod-tool present.

### Pros and Cons of the Options

#### A graph query engine between the readers and the graph

* Good, because access, consistency with the records and the query language are each handled once.
* Bad, because every reader goes through one component, which must offer every kind of query a reader needs.

#### Readers query the graph database directly

* Good, because a reader has the whole query language.
* Bad, because every reader applies the partition filter itself, and one that forgets it reads every pod on the device.
* Bad, because a reader can write into the graph, and what it writes exists on one device only and is gone after a rebuild.
* Bad, because every reader depends on the schema and the query language.

#### Each pod-tool answers queries over its own records, with no shared graph

* Good, because there is no graph to keep apart from the records.
* Bad, because a search across pod-tools is one query per pod-tool, merged by the reader.
* Bad, because a pod-tool with more than a screenful of records needs indexes and paging, so each pod-tool ends up with a query engine of its own.

#### The graph syncs among the pod's members, and each reader queries its copy

* Good, because a new device receives a graph already built.
* Bad, because two things sync where one is enough, and the two can disagree.
* Bad, because a pod's graph on one device holds data that belongs to one member only, and it would have to be kept out of what syncs.

### More Information

#### Unresolved, open and non-blocking: does a screen show a change through the engine?

Two pathways for a change to reach a screen both make sense. In the first, the screens draw from the engine: a long list of forms is paged and searched by the engine, so the forms pod-tool needs no paging or search of its own and stays passive in this. In the second, the pod-tool is where a change first appears, so a form shows its new value at once and the change syncs after. A pod-tool draws nothing itself, since the screens are React Native or Kotlin, so the second pathway is about what the screen reads first, not about the pod-tool. The two are less at odds than they look: the engine's part, taking materialized updates and answering queries, is the same under either, which is why the question does not block this decision.

## DR-2: Every update reaches the graph through the record store

### Context and Problem Statement

DR-1 said the engine "takes writes only through its interface". Read one way, a pod-tool writes into the engine whenever its own state changes, and the record store is a separate concern of the pod-tool's. Read the other way, nothing reaches the graph that was not first registered in the record store. The review of 2026-12-18 found both readings in use.

An update comes from one of two places: the member, acting on this device, or another member's device, through sync. If the two take different paths into the graph, the same records can give different graphs on two devices, and a graph built again from the record store can differ from the one it replaces.

How does an update reach the graph?

### Decision Drivers

* The same records give the same graph on every device, and a graph built again from the record store reads the same as before.
* An update from the member and an update from sync are handled the same way.
* The engine is a library and knows nothing about the record store. A client may keep its data somewhere other than the record store, so the engine cannot depend on it.
* An update can change several keys together, such as several entries added in one go.

### Considered Options

* A pod-tool writes into the engine whenever its own state changes.
* Every update is registered in the record store first, and the graph follows from the record store.

### Decision Outcome

Chosen option: "Every update is registered in the record store first, and the graph follows from the record store", because it gives the graph one way in, the same for an update from the member and an update from sync.

* **The record store first.** An update from the member and an update from sync are both registered in the record store before anything reaches the graph. Materialization cannot tell where an update came from.
* **Materialization reads the record store only.** It turns what the record store holds into nodes and relations, and writes them through the engine's interface.
* **The engine does not know the record store.** An adapter between the two carries the record store's updates to materialization; the engine sees only the updates it is handed.
* **Updates may come in batches.** One update may cover several keys, written together, rather than one key at a time.

**Example:** Alice adds an entry to her list in pod "Ginger" while Bob's entry arrives by sync. Both are registered in the record store on Alice's phone; each registration starts the list pod-tool's materialization, which reads both entries from the record store and writes them through the engine. Alice's graph holds the same two nodes it would hold if both had come by sync.

### Consequences

* Good, because the graph has one way in, and the graph built again from the record store reads the same as the one it replaces.
* Good, because a pod-tool cannot put data into the graph that no other device can derive.
* Bad, because the member's own change reaches the graph only after the record store has registered it. A screen that must show it at once shows it before the graph does (DR-1, More Information).
* Bad, because the adapter between the record store and the engine is one more part to build and keep.

### Validation

The decision holds when every node in the graph can be traced to records in the record store, an update from the member and the same update from sync give the same graph, and the engine builds and runs with no record store present.

### Pros and Cons of the Options

#### A pod-tool writes into the engine whenever its own state changes

* Good, because a change reaches the graph without waiting for the record store.
* Bad, because the graph can hold data the record store does not, which no other device has and a rebuild loses.
* Bad, because an update from the member and one from sync take different paths, and each pod-tool must keep the two consistent itself.

#### Every update is registered in the record store first, and the graph follows from the record store

* Good, because one path serves both kinds of update.
* Good, because the record store stays the authority, and the graph stays a view of it.
* Bad, because of the delay between registering an update and seeing it in the graph.

### More Information

#### Unresolved, open and non-blocking: who starts materialization?

Either the pod-tool reacts to the record store's update and materializes, or the engine reacts and calls the pod-tool's materialization. Both start from an update registered in the record store, from the member or from sync alike, and both end in the same graph, so the difference is small and does not block this decision.

## DR-3: The engine keeps each client to the partitions it was granted

### Context and Problem Statement

A partition is a tag on the data, not a database or a table of its own: every partition on a device lives in one graph, and the tag is checked on every access. So far a reader's partitions were fixed by the code that handed it its access, and a pod-tool declared at registration which partitions it reads, trusted because pod-tools are our own code.

Not every client will be a pod-tool of one pod. An assistant works across a member's pods and may send what it reads to a model outside the device. If the member granted it five pods of ten, it must not read the other five, whatever it asks for and whatever the code that registered it declared.

How does the engine keep each client to the partitions it may read?

### Decision Drivers

* A pod's data reaches only a party entitled to it.
* Which partitions a client may read is decided in one place, not by each client.
* No client can widen its access, by mistake or on purpose.
* A client may still read fewer partitions than it was granted, such as one pod of the five.

### Considered Options

* The code that hands a reader its access fixes its partitions.
* A client declares at registration which partitions it reads, and is trusted.
* The engine knows each client and its grant, and applies the grant to every query, like row-level security.

### Decision Outcome

Chosen option: "The engine knows each client and its grant, and applies the grant to every query, like row-level security", because it is the only option in which a client cannot read beyond its grant.

* **The engine knows its clients.** It keeps a registry of clients, knows which client a query comes from, and holds the partitions each client was granted. Which partitions a client is granted stays the application's and the member's decision, such as the member granting an assistant five pods; the engine holds the grant and enforces it.
* **Every query is held to the grant.** A query that names no partition reads all the client's granted partitions. A query may name fewer. A query that names a partition outside the grant fails with a permission error; it does not quietly return less.
* **The mechanism is the engine's own.** No client sees it, changes it or goes around it.

**Example:** Alice grants her assistant five of her ten pods. The assistant asks for her medication records and gets those of the five pods. It asks for pod "Rio" alone, one of the five, and gets that pod's records. It asks for pod "Taxes", which Alice did not grant, and gets a permission error.

### Consequences

* Good, because access is decided in one place, and a client with a mistaken query cannot read beyond its grant.
* Good, because a client that wants a smaller scope asks for it, with no extra setup.
* Bad, because the engine must know which client is calling, inside the app's own process.
* Bad, because every query path needs a test that a partition outside the grant contributes nothing and that naming one fails.

### Validation

The decision holds when a partition outside a client's grant contributes nothing to any of its reads, and a query naming such a partition fails with a permission error.

### Pros and Cons of the Options

#### The code that hands a reader its access fixes its partitions

* Good, because it needs no registry of clients.
* Bad, because whoever hands over the access decides it, in as many places as there are readers.

#### A client declares at registration which partitions it reads, and is trusted

* Good, because it is simple, and enough while every client is our own pod-tool.
* Bad, because nothing stops a client from declaring more than it was granted.

#### The engine knows each client and its grant, and applies the grant to every query

* Good, because no client can widen its access.
* Bad, because the engine has to tell clients apart.

### More Information

#### Open: one API for every kind of client?

Whether pod-tools and the assistant query through the same API, or each kind of client gets its own, is open. It belongs to the assistant's work, which has not started, and this record holds under either.
