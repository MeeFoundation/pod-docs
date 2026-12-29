---
status: proposed
date: 2026-12-29
---
# The graph query engine: how pods read pod data, how updates reach the graph, and who reads which partitions

> proofread by Max

This ADR holds the decision records about the graph query engine. DR-1 is this ADR's first decision. DR-2 and DR-3 come from its review on 2026-12-18:

* DR-2 settles a sentence of DR-1 that was read two ways: how updates reach the graph. On 2026-12-22 the team added that the engine starts materialization.
* DR-3 replaces how a reader's partitions were fixed: the engine now holds each client's grant and enforces it.

How pod-tools write, replace and remove their graph data is [ADR-0020](0020-pod-tools-write-replace-and-remove-their-own-graph-data.md). Search by meaning, and how it keeps to a client's grant, is [ADR-0029](0029-a-search-by-meaning-returns-only-what-its-reader-may-read.md).

## DR-1: Pods read pod data through a graph query engine

### Context and Problem Statement

A pod's data is written as records into the pod's record store, and the record store is what syncs among the pod's members. Each [pod-tool](../language/pod-tool.md), an application unit that keeps one kind of pod content, writes its own records and keeps its own internal state.

Reading that data takes more than looking records up. A pod's screen (conceptually, if we talk about a graphic UI layout and design) shows one pod-tool's data a page at a time, newest first. A search in the app finds a word in the data of several pod-tools at once.

That graph is derived from the records. Each device builds its own from the records it holds, so the same records give the same graph on every member's device, and a graph that is lost is built again from them. One graph for each identity on a device holds every pod that identity is in. Both properties break if readers reach the graph database themselves. A reader that writes into the graph creates data no other device has and the next rebuild loses. And every reader depends on the database's schema and query language, so a change to either touches all of them.

How do pods query pod data as a graph without reaching the graph itself?

### Decision Drivers

* A pod's data reaches only a party entitled to it: a pod's screens and pod-tools read that pod alone.
* The record store is the only thing that syncs among a pod's members. The graph on each device follows from the records, and nothing else writes it.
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

* **It provides an interface for pod-tools to reflect their internal state as graph representations that conform to their ontology.** A pod-tool registers its materialization with the engine. Which state is reflected, and as what, is the pod-tool's to decide; the engine holds only what a materialization writes and never reaches into a pod-tool's state on its own. How an update gets there is DR-2.
* **It depends on no pod-tool.** Pod-tools are consumers of that interface, not parts of the engine. The record store and the engine work with no pod-tool present, and a pod-tool is added or removed with no change to the engine.
* **It keeps data apart in partitions,** and keeps every reader to the partitions it was granted. In the app a partition holds one pod's data; the engine gives a partition no other meaning. How the engine enforces the grant is DR-3.
* **It answers queries.** It finds, counts and pages through the data by type, field, subject, pod-tool and partition, and reads the types the data is typed by.
* **It searches by meaning.** It keeps indexes of texts with their vectors, finds the texts nearest to a vector, and holds each search to the reader's grant. It makes no vectors itself ([ADR-0029](0029-a-search-by-meaning-returns-only-what-its-reader-may-read.md)).
* **It writes no records.** Every update reaches the graph through the record store first (DR-2).
* **It owns the graph database.** No code outside the engine opens the database or uses its query language; every use of the database is one of the engine's interfaces.

**Example:** Alice opens a list in her pod "Ginger" whose pod-tool holds 50 entries, some written by Bob on his laptop. Bob's entries reached her phone through the record store and were materialized into her graph as they arrived. Her screen asks the engine for that pod-tool's newest 20, and gets "entry 49" down to "entry 30" and a total of 50. Bob's phone, asking the same of its own engine, gets the same page from the same records.

### Consequences

* Good, because the record store stays the only thing that syncs among a pod's members, and a device's graph can be built again from it at any time.
* Good, because which partitions a read reaches is decided in one place, for every reader.
* Good, because a query across pod-tools or across pods is one query.
* Good, because the graph database and its schema can change behind the engine with no reader changed.
* Bad, because data reaches the graph shortly after it reaches the record store, not at once: an artifact one pod-tool produces is readable by another through the engine some milliseconds later, and a large backlog over a longer time. How a screen hides that delay, as with optimistic updates, is the UI's design, not the engine's.
* Neutral, because a pod-tool's state is readable only as far as it is materialized through the engine's interface. Pod-tools offer no other way to read their state, so what a pod-tool keeps out of the graph no other reader reaches.
* Bad, because this ADR doesn't handle concurrency. Data can be in the graph but not yet synced to Alice's other devices, and a read waits behind a write that holds the graph's lock. Both are open (More Information).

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

#### Open: concurrency

This ADR doesn't decide how the engine handles concurrent work, and these are open:

* **Data in the graph that hasn't synced yet.** A device can hold graph data whose records haven't reached the member's other devices. What a reader may assume about such data is open.
* **Reads waiting behind writes.** A write holds the graph's one write lock for its whole duration, and every read waits behind it. The chat load test measured this with a chat written as one key and rewritten whole on every send: at about 5,000 messages, reading the newest 50 took about 1.5 minutes, against under 0.1 s with nothing writing. With one key per message, each write stays small and the same read takes about 0.12 s at 10,000 messages on a PC. A pod-tool that writes much under one key brings the wait back. How the engine lets reads and writes run at the same time is open.

## DR-2: Every update reaches the graph from records that sync

### Context and Problem Statement

The accepted DR-1 said the engine "takes writes only through its interface". Read one way, a pod-tool writes into the engine whenever its own state changes, and keeps the record store up to date separately. Read the other way, nothing reaches the graph that wasn't first registered in the record store. The review of 2026-12-18 found both readings in use.

An update comes from one of two places: the member, acting on this device, or another member's device, through sync. If the two take different paths into the graph, the same records can give different graphs on two devices, and a graph built again from the record store can differ from the one it replaces.

How does an update reach the graph?

### Decision Drivers

* The same records give the same graph on every device, and a graph built again from the record store reads the same as before.
* An update from the member and an update from sync are handled the same way.
* Nothing is in the graph that doesn't sync. Not byte for byte, but in what it says: every piece of graph data comes from records that sync.
* The engine, the pod-tools and the record store are separate, and each can be used without the others. So the engine can't depend on the record store.
* An update can change several keys together, such as several entries added in one go.

### Considered Options

* A pod-tool writes into the engine whenever its own state changes.
* Every update is registered in the record store first, and the graph follows from the record store.

### Decision Outcome

Chosen option: "Every update is registered in the record store first, and the graph follows from the record store", because it gives the graph one way in, the same for an update from the member and an update from sync.

* **Graph data comes only from records that sync.** Nodes and relations come from data records, which sync through the record store. Vectors are made from data records and are meant to sync as private records between the member's own devices ([ADR-0020](0020-pod-tools-write-replace-and-remove-their-own-graph-data.md)). A pod-tool can keep other data elsewhere, but it may not put that data into the graph. This is a rule for how the engine is used, not something the engine makes impossible.
* **The record store first.** An update from the member and an update from sync are both registered in the record store before anything reaches the graph. What materialization writes does not depend on where an update came from.
* **The engine starts materialization.** A pod-tool registers its materialization with the engine. Updates reach the engine as typed events, one at a time or in batches, and the engine calls the materialization registered for the event's type. The materialization writes the graph through the engine's interface. It is the pod-tool's code, so what goes into the graph stays the pod-tool's decision.
* **Whoever holds the data produces the events.** For the record store, an adapter turns its updates into events. An event is sent once the pod-tool can read what it announces, payload included. A pod-tool that keeps its synced data in another store brings its own producer. After a start, the app sends an event for each pod, so every materialization catches up, also into a graph that was made again.
* **The engine does not know the record store.** It sees events and their types, never where they came from.
* **Updates may come in batches.** One update may cover several keys. Each key is written whole, but the batch isn't written as one unit ([ADR-0020](0020-pod-tools-write-replace-and-remove-their-own-graph-data.md), DR-2).

**Example:** Alice adds an entry to her list in pod "Ginger" while Bob's entry arrives by sync. Both are registered in the record store on Alice's phone. Materialization reads both entries from the record store and writes them through the engine. Alice's graph holds the same two nodes it would hold if both had come by sync.

### Consequences

* Good, because the graph has one way in, and the graph built again from the record store reads the same as the one it replaces.
* Good, because a pod-tool can't put data into the graph that no other device can derive.
* Bad, because the member's own change reaches the graph only after the record store has registered it. A screen that must show it at once shows it before the graph does (DR-1, More Information).
* Bad, because the adapter between the record store and the engine is one more part to build and keep.
* Bad, because the engine runs pod-tool code, so a materialization that fails or runs long affects the engine's other work.

### Validation

The decision holds when every node in the graph can be traced to data records in the record store, every vector to data records, an update from the member and the same update from sync give the same graph, the engine calls a registered materialization for each event, and the engine builds and runs with no record store present.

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

#### Who starts materialization

Two ways were open: the pod-tool reacts to the record store's update and calls the engine, or the engine receives the update and calls the pod-tool's materialization. Both start from the same events and end in the same graph. The team chose the second on 2026-12-22, so that one component is visibly responsible for materialization and a pod-tool carries less of the wiring.

#### Open: how events are delivered

* The types of events, how a pod-tool registers them and how a batch is shaped are not decided.
* Whether the record store offers a subscription, or an app polls it, is open.
* Events can be lost, for example from a full buffer. Catching up by revision (ADR-0020, DR-2) is what keeps the graph correct.

## DR-3: The engine keeps each client to the partitions it was granted

### Context and Problem Statement

A partition is a tag on the data, not a database or a table of its own: every partition on a device lives in one graph, and the tag is checked on every access. Until now, the code that handed a reader its access fixed its partitions. A pod-tool declared at registration which partitions it reads, and was trusted, because pod-tools are our own code.

A pod-tool is granted every pod it serves, but works in one at a time. An assistant works across a member's pods and may send what it reads to a model outside the device. If the member granted it five pods of ten, it must not read the other five, whatever it asks for and whatever the code that registered it declared.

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

* **The engine knows its clients.** It keeps a registry of clients, knows which client a query comes from, and holds the partitions each client was granted. The app and the member still decide which partitions a client is granted, for example when the member grants an assistant five pods. The engine holds the grant and enforces it.
* **Every query is held to the grant.** A query that names no partition reads all the partitions its client reaches: the whole grant, or the one partition where the client is limited to it. A query may name fewer. A query that names a partition outside the grant fails with a permission error. It doesn't quietly return less. A search by meaning is held to the grant in the same way ([ADR-0029](0029-a-search-by-meaning-returns-only-what-its-reader-may-read.md)).
* **Work in one pod reaches that pod alone.** A materialization, and a pod-tool's own work in a pod, go through a client limited to that pod's partition. The engine limits the client it gives a materialization to the partition of its events, and the app or the pod-tool limits a client the same way for other work in a pod. A limited client reads, writes and searches that partition alone, also where a query names no partition, and can't be widened. A client that works across pods, such as an assistant, keeps its whole grant.
* **The mechanism is the engine's own.** No client sees it, changes it or goes around it.

**Example:** Alice grants her assistant five of her ten pods. The assistant asks for her medication records and gets those of the five pods. It asks for pod "Rio" alone, one of the five, and gets that pod's records. It asks for pod "Taxes", which Alice did not grant, and gets a permission error. The chat pod-tool is granted all ten pods. While it materializes "Rio", its query that names no pod returns "Rio" alone, and one that names "Taxes" fails.

### Consequences

* Good, because access is decided in one place, and a client with a mistaken query cannot read beyond its grant.
* Good, because a client that wants a smaller scope asks for it, with no extra setup.
* Bad, because the engine must know which client is calling, inside the app's own process.
* Bad, because the limit covers only the graph and the search indexes. A pod-tool gets records from the app, past the engine.
* Bad, because every query path needs a test that a partition outside the grant contributes nothing and that naming one fails.

### Validation

The decision holds when a partition outside a client's grant contributes nothing to any of its reads, and a query naming such a partition fails with a permission error. It also needs a materialization to read and write nothing outside the partition of its events.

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

Whether pod-tools and the assistant query through the same API, or each kind of client gets its own, is open. It belongs to the assistant's work, and this record holds under either.
