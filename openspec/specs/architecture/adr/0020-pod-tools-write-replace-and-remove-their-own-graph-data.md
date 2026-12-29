---
status: proposed
date: 2026-12-22
---
# Pod-tools: the makers of pod data, the drivers of its graph data's lifecycle, and versioned whole

> proofread by Max. Changes made by Claude on 2026-12-29 await proofread.

This ADR holds the decision records about [pod-tools](../language/pod-tool.md). DR-1 to DR-3 were reviewed on 2026-12-18 and, with DR-4, on 2026-12-22. DR-5 was added on 2026-12-29. How a pod's data reaches the graph, and who may read which partition, are the graph query engine's records in [ADR-0019](0019-pods-read-through-a-graph-query-engine.md). How a pod-tool's records reach the record store is the data access layer, [ADR-0022](0022-pod-tools-reach-the-record-store-through-a-data-access-layer.md).

## Terms

The records below name these components:

* **app**: what a member installs, such as the Android app 1.234 on Alice's phone. It links pod-engine.
* [**pod-engine**](../language/pod-engine.md): the library an app links. It ships the record store, the graph query engine and the pod-tools.
* **graph query engine**: the part of pod-engine that holds the graph and materializes records into it ([ADR-0019](0019-pods-read-through-a-graph-query-engine.md)).

They also use four kinds of data:

| term | what it is | where it lives | syncs |
|---|---|---|---|
| [data records](../language/data-record.md) | what a pod-tool writes for the pod; the authoritative source of the pod's data | the pod's record store | to every member of the pod |
| [graph data](../language/graph-data.md) | nodes and relations materialized from data records; what readers query | the graph on each device | never; each device materializes its own |
| [private records](../language/private-record.md) | data that belongs to one member and is meant to be kept across that member's devices, such as vectors for search by meaning | a store of its own, not built yet | between the member's own devices, once built |
| [tool-private data](../language/tool-private-data.md) | data a pod-tool or its materialization keeps for itself and doesn't put in the graph | no store of its own; it may live in memory | never |

Tool-private data may turn out not to be needed. A pod-tool also reads its own data records, to materialize them and to edit a mergeable-document.

## DR-1: Pod data comes only from pod-tools

### Context and Problem Statement

A pod's data could come from more than one place: from the pod-tools the members use, or from pod-engine deriving data on its own. Pod-tools and pod-engine also see that data differently. To a reader, the pod's data is what it reads from the graph. To pod-engine, the pod's data is the data records that the record store syncs, and the graph is only a view of them. The two can differ: a record can mark part of its content as deleted, and that content never reaches the graph.

Who makes a pod's data?

### Decision Drivers

* Every piece of a pod's data can be traced to the pod-tool that made it, and through that pod-tool to the member it was made for.
* The record store stays the authority, and the graph stays a view of it ([ADR-0019](0019-pods-read-through-a-graph-query-engine.md), DR-2).
* Pod-tools in one pod benefit from each other's data: a note can use what a calendar knows.
* A pod's data stays in its pod.

### Considered Options

* Only pod-tools make a pod's data records; pod-engine makes none.
* Pod-engine also makes data records of its own, alongside the pod-tools'.

### Decision Outcome

Chosen option: "Only pod-tools make a pod's data records", because then every data record has one maker that is responsible for it, and pod-engine carries data without producing any.

* **Pod-engine makes no data records.** Every data record in the record store was written by a pod-tool, on behalf of a member.
* **A pod-tool moves no data itself.** Pod-engine ships it, and it uses the record store and the graph query engine as their client. It writes its data records through the data access layer (ADR-0022), reads the pod's data from the graph through the graph query engine, and registers with the graph query engine the materialization that turns its data records into graph data. The engine calls that materialization when data records arrive (ADR-0019, DR-2). There is no other way into the graph.
* **The pod-tool decides its ontology.** The pod-tool, not the graph query engine, decides which types its data takes. The knowledge of the ontology that a materialization needs can live apart from its code, so the materialization stays small. Some of a pod-tool's types can come from the app, as Info's claim types do; they are then part of the version the pod-tool registers, so an app that changes them registers another version (DR-3).
* **Pod-tools in one pod read each other's graph data.** Each node is marked with the pod-tool that made it, but the mark restricts nothing: any pod-tool in the pod can read it. Which versions of the other pod-tool's data a pod-tool reads is DR-4. Pods stay separate, because a pod-tool works in a pod through a client limited to that pod, which the graph query engine enforces (ADR-0019, DR-3).

**Example:** Alice's notes pod-tool writes the note "flea treatment on the 3rd" as data records in pod "Ginger". Its materialization writes the note into her graph, marked as the notes pod-tool's. Her calendar pod-tool in the same pod reads the note from the graph and offers a reminder for the 3rd. A pod-tool in her pod "Travel" doesn't see the note.

### Consequences

* Good, because every data record and every node can be traced to the pod-tool that made it.
* Good, because pod-tools in one pod combine their data without any arrangement between them.
* Bad, because anything pod-engine would derive for a pod has to be done by a pod-tool.
* Neutral, because vectors for search by meaning are made outside any pod-tool today. Each device keeps its own in its search index, and they don't sync. Keeping them as private records, and whether a utility pod-tool that the member never sees should make them, is left for later.

### Validation

The decision holds when no code in pod-engine outside a pod-tool writes a data record, every node in the graph names the pod-tool whose data records it was materialized from, and a pod-tool reads other pod-tools' nodes in its own pod and none from other pods.

### Pros and Cons of the Options

#### Only pod-tools make a pod's data records

* Good, because each data record has one maker, and pod-engine doesn't have to understand any of it.
* Bad, because something pod-engine could derive once has to be derived by a pod-tool instead.

#### Pod-engine also makes data records of its own

* Good, because pod-engine could derive data, such as summaries, without a pod-tool.
* Bad, because data then has two kinds of maker, and pod-engine has to understand what it makes.

### Open Questions

* **Where private records live.** Whether they go in a pod of one member, in the store of the member's own identity data, or in a new store is open. So is whether pod-tools share one space for private data or each keeps its own; one shared space is the working hypothesis. Vectors from different models can't be searched together, so with a new model the old vectors are removed and computed again from the data.

## DR-2: Pod-tools write, replace and remove their own graph data, and write it again from the records when it is lost

### Context and Problem Statement

Readers (any consumer of the query API) read pod data through the graph query engine ([ADR-0019](0019-pods-read-through-a-graph-query-engine.md)). Each pod-tool writes its data records to the pod's record store, which syncs among the pod's members. On each device, every update registered in the record store is materialized into the graph: turned into nodes and relations and written through the engine, key by key. A key is the unit that a materialization writes and replaces. The pod-tool chooses its keys: usually one key per item, such as a note, holding every data record written for that item. One update can cover several keys. The graph stays on the device across restarts.

So the graph's data has a lifecycle of its own, alongside the data records' lifecycle:

* It comes in when a data record is materialized.
* It is replaced when the data records behind it change, or when the pod-tool is replaced by another version (DR-3).
* It leaves when:
  - a data record is deleted, which leaves the record's tombstone in the record store;
  - a pod-tool is taken out of the app;
  - the member leaves a pod, or is removed from it;
  - the app ships another registry of types, or the engine changes its own storage schema.
* It has to survive failures: the app dies in the middle of a write, the disk fills up, power is lost and the graph's file is damaged, or a second process opens the same graph.

The engine knows nothing about the record store (ADR-0019, DR-2). So it can't tell data that is still wanted from data that isn't, or data that was lost from data that was never written. Who drives each step of the lifecycle, what does each failure leave behind, and how does lost data come back?

**Example:** Alice's app replaces its forms pod-tool with a new version. The old version's nodes have to leave every pod's part of the graph. The engine can't see that nobody wants them any more, so unless something removes them, they stay forever.

### Decision Drivers

* The graph is derived. Every node was made from data records the record store still holds, so whatever the graph loses can be made again.
* The engine can't see a pod-tool's data records, so only the pod-tool's side can tell what its part of the graph should hold.
* A rule that guesses wrong is worse than no rule. A rule that removes data it misjudges loses that data, and nothing writes it again.
* A failure must never leave a half-written key. After a crash, a key holds either its new content or its old content, never a mix, so the pod-tool can tell exactly what to write again.
* The pod-tools and the app are our own code. A pod-tool that breaks the lifecycle has a defect to fix in that pod-tool; the engine doesn't handle it. The records they read are not all their own: a record that arrives by sync was written on another device, possibly by a modified app.
* Writing a pod-tool's data again is affordable at today's data sizes.

### Considered Options

* The engine manages the lifecycle by its own rules.
* Each pod-tool drives its own data's lifecycle by explicit calls, and the app drives what spans pod-tools.

### Decision Outcome

Chosen option: "Each pod-tool drives its own data's lifecycle by explicit calls, and the app drives what spans pod-tools", because only the pod-tool's side sees both its data records and what was written to the graph, and rewriting derived data from its source can't lose anything.

The engine changes the graph only when a materialization or the app tells it to, and every write it accepts either completes fully or doesn't happen at all. The rest of this section follows the data through its life. It leaves out how a pod-tool being removed from one pod reaches the graph; that needs machinery of its own.

**Example:** the life of one of Alice's notes on her phone, in the pod "Ginger".

| what happens | who does what | what the graph holds |
|---|---|---|
| Alice writes the note "flea treatment on the 3rd" | the notes pod-tool writes the note as data records; its materialization writes the note's key | the note |
| Alice edits the note | the notes pod-tool writes the edit to the record store; its materialization writes the key again | the edited note, under the same node id |
| an app update brings a new version of the notes pod-tool | the old version is unregistered along with its data; the new one registers and materializes every note from the data records (DR-3) | the same notes, under new node ids, in the new shape |
| the app is killed while 500 notes are being written | nothing at that moment; the engine drops its own unfinished bulk write when the graph next opens | for every key, either all of it or none of it |
| the app starts again | the notes materialization compares its keys with the data records and writes what is missing | all 500 notes |
| Alice deletes the note | the notes pod-tool deletes the note's data records; its materialization removes the note's key | nothing of the note |

#### Coming in

* **Graph data comes only from materialized data records.** Every node belongs to one pod-tool and one key, so it can always be traced to the pod-tool whose data records it came from, and that pod-tool can remove it. A subject, the thing claims are about, is a node like any other, written by a pod-tool's materialization and removed by the same pod-tool once nothing of its own refers to it.
* **Records are untrusted input.** A materialization takes who wrote what from the record store, never from a record's content: a note's author is the member who placed the note, and each edit's writer is the member whose device signed it. A record it can't read doesn't stop the others. What one key can hold is bounded, because any member can make a key grow.
* **The engine gives every node its id, and nothing stored outside the graph uses that id.** A materialization names each node within its key, and the engine gives the node a random id on the device. The node keeps that id as long as its key holds it, and gets a new one when the graph is rebuilt. Anything kept longer than one read, such as a citation or a saved search result, refers to the node by pod-tool, key and name, and finds it again by them. The id can't come from the data: records sync to every member of the pod, and any member could choose an id that collides with someone else's. A data record can also materialize into several nodes, and each needs its own id.

#### Being replaced

* **Writing a key again replaces exactly what the key held.** Its old nodes and relations are removed and the new ones are added. A node that keeps its name keeps its id. Nothing under any other key changes, even if it pointed at a replaced node.
* **Each key carries a revision chosen by the pod-tool**, a marker that changes when the key's data records change. When catching up after a start, the materialization rewrites the keys whose revision differs from what the data records give. That repairs a key that is missing or out of date, and a key written only in part, which the engine keeps with no revision.
* **A change of ontology comes with a new version of the pod-tool** (DR-3). The engine doesn't check compatibility. Two pod-tools may declare the same type, and either may write it.

#### Leaving

* **The engine collects no garbage.** No engine rule removes anything from the graph. A node stays until the pod-tool that wrote it removes it, even if other nodes still point at it. Every removal is a call made by a pod-tool or by the app.
* **Each way out has one call and one caller.**

  | data leaves because | what is called | by whom |
  |---|---|---|
  | a data record is deleted, or no longer makes a node | the key is written again, or removed | the pod-tool |
  | a pod-tool leaves the app, or is replaced by a new version | everything it wrote, in every partition, is cleared in one step, and it is unregistered | the app |
  | the app ships another registry of types, or the engine changes its storage schema | the graph is rebuilt empty, with every pod-tool still registered | the engine, when it opens the graph |
  | a text searched by meaning is deleted | its entry is removed from the search index | the code that added the entry |
  | a pod-tool leaves the app | its entries are removed, or the index is rebuilt | the app |
  | the member leaves a pod, or is removed from it | everything from the pod is taken out of the graph and of every search index, in one call | the app |

* **The search index keeps its own copy of each text.** Removing a node doesn't remove its index entry, so deleted text stays findable until its entry is removed. An index can't list its entries today, so the way to check one is to rebuild it.

* **Unregistering removes only the registration.** A pod-tool that wants to leave no data behind either removes its keys first, or asks the engine to clear its data and unregister it in one step. A pod-tool that does neither leaves its data behind, and that is a defect in the pod-tool.
* **The graph keeps no tombstone.** When the record store reads a data record as deleted, its materialization removes the record's nodes. If the record reads again, the materialization writes the key again. How records are deleted is the record store's decision ([ADR-0017](0017-keri-identity-layer.md), DR-17), and the record store deletes nothing yet. A key must not follow a record's id where a record is replaced by a new one, or every edit would change its node ids and break what refers to them.

#### Surviving failures

* **Every write either completes fully or doesn't happen.** After a failure or a crash, each of these is found either complete or not done at all:
  * writing or removing one key;
  * a bulk write, which loads many keys into an empty part of the graph at once;
  * clearing a pod-tool's data and unregistering it;
  * rebuilding the graph for another registry, which keeps every pod-tool's registration even if the rebuild is cut short;
  * adding an entry to a search index.

  Outside a bulk write, a write of many keys is complete per key, not as a batch. A crash in the middle keeps the keys already written, and catch-up writes the rest.
* **What each failure leaves, and how the data comes back.**

  | failure | what the graph holds afterwards | who notices | how the data comes back |
  |---|---|---|---|
  | the app dies while a key is being written | the key as written, or as it was before | the materialization, during catch-up, by its revision | the materialization writes the key again |
  | the app dies during a bulk write | none of the bulk write's keys | the engine, which drops the bulk write; then the materialization | the materialization writes the keys again |
  | the app dies between keys | the keys written before it died | the materialization, during catch-up | the materialization writes the missing keys |
  | a bulk write fails, for example on a full disk | none of the bulk write's keys | the engine | the engine immediately writes the same keys one at a time |
  | part of a key can't be stored, or doesn't fit its ontology | the key without that part, marked to be written in full next time | the materialization, through the engine's report of what was left out | the next write of the key runs in full; a node that doesn't fit stays out until its pod-tool is fixed |
  | the app dies while the graph is being rebuilt for another registry | every registration, and no data | the engine, when it opens the graph | the engine finishes the rebuild, and every materialization writes its data again |
  | the app dies while a pod is being removed | what the call had not reached yet of the pod; the graph goes last | the app, which finds data of a pod the member is no longer in | the app makes the call again |
  | the app dies while a search index is being written | every entry either whole or absent; an index cut short while being created opens empty | the index's owner | the owner adds its entries again |
  | power is lost or the storage fails, and the graph's file is damaged | files the engine can't read | the engine, which reports the graph as unavailable and leaves the files as they are | the app removes the graph and opens a new one; every materialization writes its data again |
  | the graph opens, but some reads fail | the graph as it is | each failing read is reported | open (see Open Questions) |
  | a second process opens the same graph | the first process's graph, unchanged | the engine, which refuses the second open | nothing to repair; when the first process ends, including by a crash, the graph is free again |

* **The engine undoes only its own unfinished work.** It drops an unfinished bulk write, finishes a rebuild it started, and rebuilds the graph when it is opened with another registry. It repairs nothing else, and it never decides that the graph is damaged or out of step with a pod-tool.
* **A pod-tool notices its own losses.** Its materialization compares the keys and revisions the engine holds for it with its data records. Update events trigger these comparisons, but events can be lost, so catching up by revision is what makes the graph correct. A pod-tool can also mark each run of its materialization as started and completed: a run that started, never completed and is past its timeout means its data is suspect, and that data is written again.
* **A graph that can't be read is the app's to replace.** The engine reports it and touches nothing. The app decides to remove the graph and open a new one, and the materializations fill it again.
* **Every repair is a rewrite from the data records.** A key, a pod-tool's data or the whole graph, whichever is suspect, is written again from the data records it was made from. Rewriting everything is the repair of last resort, and at today's data sizes it is enough for every case above.

### Consequences

* Good, because the engine has no rule that can guess wrong and remove data.
* Good, because every step of the lifecycle has one caller, so data left behind points to the call that was missed.
* Good, because a crash leaves every key whole, old or new, so catch-up finds exactly what to write again and no reader ever sees a half-written key.
* Good, because every repair is the same operation, rewriting from the data records, which is the normal path and is already tested.
* Bad, because a missed call leaves data in the graph forever. Nothing notices a pod-tool that left without cleaning up.
* Bad, because a repair or a new version rewrites a pod-tool's whole data, and recomputes the vectors for its texts searched by meaning. A full rewrite hasn't been timed on a phone. A catch-up that writes nothing takes 25 s there for a chat of 6,000 messages.
* Bad, because every pod-tool does its own checking, and one that checks nothing keeps what it lost until the whole graph is rebuilt.
* Bad, because a node id can't be stored outside the graph, so everything stored refers to nodes by pod-tool, key and name instead.
* Bad, because when a pod-tool leaves, its graph data goes with it, so other pod-tools lose what they read from it, while its data records stay in the record store.

### Validation

The decision holds when the graph query engine's specs state the engine's side and its tests prove it:

* The [storage spec](../../components/mee-pdn/graph-query-engine/storage/spec.md) states that a write cut short is either complete or not done, a search index's entries included; that the engine repairs nothing on its own; that an unreadable graph is reported and left as it is; and that one graph is held by one process.
* The [materialization interface spec](../../components/mee-pdn/graph-query-engine/materialization-interface/spec.md) states that writing or removing a key takes out what the key held and nothing else; that the engine gives every node its id; that registering follows DR-3; that the engine collects no garbage and a pod-tool cleans up after itself; and that a failed bulk write falls back to one key at a time.
* The [vector index spec](../../components/mee-pdn/graph-query-engine/vector-index/spec.md) states that an index whose creation was cut short opens empty.

Every scenario in those specs is a test of the engine. The tests of a write cut short kill a real process at a chosen point in the write, then open the graph again and check what is left. Each pod-tool also has a test that after a deletion, an update and a restart, the keys the engine holds for it are exactly those its data records give, and that deleted text is no longer found by search.

### Pros and Cons of the Options

#### The engine manages the lifecycle by its own rules

For example, a garbage collector that removes nodes nothing points at, a check that refuses an ontology the stored data doesn't fit, or a rebuild whenever a read fails.

* Good, because no pod-tool has to clean up after itself or check anything.
* Bad, because the engine can't tell data no longer wanted from data still wanted, or damage from data it doesn't understand. A rule that guesses wrong removes data that nothing writes again.
* Bad, because every rule runs unasked on every device, which makes the engine harder to reason about and more fragile.

#### Each pod-tool drives its own data's lifecycle by explicit calls, and the app drives what spans pod-tools

* Good, because the pod-tool's side sees what the engine can't: its data records, and whether its last run finished.
* Good, because rewriting derived data from its source loses nothing.
* Bad, because a missed call goes unnoticed, and a repair is coarse: a pod-tool's whole data, or the whole graph.

### Open Questions

* **Node ids.** Ids are random because the engine's specs and code make them so. Whether an id should instead be derived from the node's address, which would be the same on every device, or be "random, but not quite" to fit KERI and self-addressing identifiers ([ADR-0017](0017-keri-identity-layer.md)), is open.
* **Links that outlive a rebuild.** A link that Alice sends Bob, or a claim one pod-tool makes about another's node, needs a name that is the same on every device and across versions. Whether that is the pod-tool, key and name, or an ontology URI, and who resolves it, is open.
* **Several writers under one key.** In a mergeable-document every member may write, so one key holds several writers' operations. What a materialization does with them is up to each pod-tool, and no rule covers it.
* **Run markers.** Is marking a run as started and completed up to each pod-tool, or a shared mechanism in the app? Where is the marker kept, and what timeout makes a run suspect?
* **Registry changes that keep data.** Today, another registry rebuilds the whole graph. Keeping the nodes whose types the new registry still has would make app updates cheaper, at the cost of deciding what happens to the rest.
* **A write that fails for a reason other than its data.** When a key's write fails, the engine tries each of its nodes on its own and writes the key without the ones that fail, keeping no revision so catch-up writes it again. A full disk takes the same path, so until there is room the key can hold less than before. Whether the engine should refuse the whole write instead is open.
* **Partial damage.** A graph that opens but fails some reads reports each failing read. Whether the app should treat repeated failures as a sign to rebuild the graph, and after how many, is open.
* **Removing a pod-tool from one pod.** When it happens, who sees it, where it is recorded and what happens to its records are open. Without an answer, the next catch-up would write its data back.

## DR-3: A new version of a pod-tool replaces the old one on a device and materializes its data from scratch

### Context and Problem Statement

An app update can bring a new version of a pod-tool, with a new ontology, serialization format or materialization. The graph data on the device was written by the old materialization, and the old version may also have kept tool-private data.

How does a new version of a pod-tool take over from the old one on a device?

How versions that run side by side in one pod stay in agreement is DR-4.

### Decision Drivers

* A new version must not depend on the old version's graph data being right for it.
* The record store's data is the source, and anything derived from it can be made again.
* Rewriting a pod-tool's data from its records must be affordable. It is assumed to be at today's data sizes (DR-2).
* The graph query engine needs to know which pod-tools, and which versions of them, it has, to call their materializations and to grant them partitions (ADR-0019, DR-3).

### Considered Options

* A new version replaces the old one as a whole: the old one leaves the engine's list of registered pod-tools along with its graph data, and the new one materializes everything from the data records.
* A compatible version keeps the old graph data and rewrites it in the new shape; an incompatible one registers as a different pod-tool.
* Each version ships a migration of the graph data from the version before it.

### Decision Outcome

Chosen option: "A new version replaces the old one as a whole", because it is the same operation as every repair in DR-2, rewriting from the data records, and asks nothing of a version beyond reading the data records.

* **The graph query engine keeps a list of its registered clients.** A pod-tool registers its name and version there, with its ontology and materialization, and the list holds the partitions it is granted (ADR-0019, DR-3). Registering the same version again changes nothing, so restarting the app is not an update. Registering another version is refused until the old one has left.
* **One pod-tool of each kind at a time.** A pod-tool has a kind, such as `chat` or `notes`. The app gives its members no choice between two pod-tools of one kind: not two chats, and not two versions of one chat. A pod-tool may hold more than one kind in the graph, such as Info's claims and subjects, and a takeover removes all of them. Any mix of versions of different kinds is allowed: notes 1 with chat 2, but never chat 1 with chat 2.
* **On an update, the old version leaves and the new one comes in.** The app unregisters the old version, which clears everything it wrote to the graph, and then registers the new one, which materializes its part of the graph from the data records.
* **A version covers everything that shapes the data:** its types, serialization formats, materialization and the update events it takes. A change to any of them is a new version. An app release that changes none of them isn't.
* **What others can refer to is part of the pod-tool's contract.** The kinds, keys and node names that other pod-tools can refer to stay the same across versions. Changing them is a new major version (DR-4).
* **The record store's format doesn't depend on a pod-tool's version.** How data records are stored is up to the data access layer (ADR-0022); changing that is separate from versioning a pod-tool.
* **Tool-private data is rebuilt, not migrated.** A new version drops the old version's tool-private data and computes its own from the data records.

The engine's spec today replaces a kind's ontology when it is registered again, and has no version. It changes when this decision is built.

**Example:** Alice's app updates the forms pod-tool from 1.2 to 1.3. On her phone, forms 1.2 is unregistered and its nodes leave every pod's part of the graph; forms 1.3 registers and materializes every form in every pod from the data records. If forms 1.3 also brings a new type, the app ships a new registry of types, the graph is rebuilt, and every pod-tool materializes its data again.

### Consequences

* Good, because a version needs no migration code, and an update takes the same path as a repair.
* Good, because after an update the graph holds what the new version makes of the data records, whatever the old version left.
* Bad, because every update rewrites the pod-tool's whole data, and recomputes the vectors for its texts searched by meaning.
* Bad, because while data is rewritten, readers see an empty or partial graph, and reads wait behind the writes (ADR-0019, DR-1). A new type empties the whole graph, not one pod-tool's part of it.

### Validation

The decision holds when, after an update, the graph holds nothing the old version wrote, the new version's part of the graph matches what it materializes from the same data records on a fresh device, and only the new version is registered. Registering the same version again changes nothing, and registering another version of a kind is refused until the first has left.

### Pros and Cons of the Options

#### A new version replaces the old one as a whole

* Good, because there is one way to take over, and it's the same as the way to repair.
* Bad, because the cost of an update grows with the pod-tool's data.

#### A compatible version keeps the old graph data and rewrites it in the new shape

* Good, because a small change costs a rewrite in place instead of clearing and rebuilding.
* Bad, because someone has to judge which versions are compatible, and a wrong judgment leaves graph data the new version doesn't expect.

#### Each version ships a migration from the version before it

* Good, because nothing is rewritten from the data records.
* Bad, because every pair of versions needs a transformation, written and tested.
* Neutral, because it can be added later for a pod-tool whose data is too large to rewrite.

### Open Questions

* **Private records of an older version.** Which private records of an older version are kept, and which the new version removes, is open.
* **How a pod-tool proves which version it is.** A pod-tool identifies itself by its name and version, which proves nothing. Whether a registration holds an identity and a hash of each version, shipped with the app, is open.

## DR-4: Versions of a pod-tool share a pod through version numbers that records carry

### Context and Problem Statement

Members update their apps at different times. Alice runs chat 1.2 and Bob runs chat 1.3, both write in one pod, and neither has to update before the other. The records of both sync to both. One pod-tool also reads another's graph data (DR-1), and the one it reads from can change.

"Agreement" means that members see the same content, not that every implementation builds it identically. If one version builds a word as `concat(h, ol, i, day)` and another as `concat(ho, li, da, y)`, both show "holiday", and they agree.

How do versions of a pod-tool share a pod, and how does a pod-tool know which versions of another's data it can read?

### Decision Drivers

* No member is forced to update before others can write.
* A member isn't left unaware of content their version can't show.
* The graph on a device holds one version of a pod-tool (DR-3).
* A pod-tool that reads another's data keeps working when the other changes.

### Considered Options

* Every data record names the version of its format, versions of a pod-tool follow semantic versioning, and a pod-tool declares which versions of another's data it reads.
* Records carry no version; every pod-tool reads everything and relies on convention.
* Every member updates before anyone writes with a new version.

### Decision Outcome

Chosen option: "Every data record names the version of its format", because it lets versions work side by side and makes an incompatibility visible instead of guessed.

* **Every data record names the version of its format,** not of the pod-tool that wrote it (DR-5).
* **Versions of a pod-tool follow semantic versioning.** A change to the kinds, keys or node names that other pod-tools refer to is a new major version.
* **A pod-tool is asked to read all its older formats.** As a good practice, its developer keeps each version able to read every format that an earlier version wrote, across major versions too. Nothing in pod-engine checks or enforces this.
* **A pod-tool declares which versions of another's data it reads:** whole major versions, with the option to leave out a version that broke compatibility by mistake. These are versions of the other pod-tool on the reader's own device, which wrote the graph it reads.
* **A newer record is not dropped silently.** What a pod-tool does with a record of a newer format version is its developer's choice. It can show what it can, such as the text with a note that a newer version wrote it, or tell the member that there is content to update for.
* **A change that needs a new version gets one.** The engine can't check this, so review does.

**Example:** Bob, on chat 1.3, reacts to Alice's message. Alice, on chat 1.2, doesn't know reactions. Her chat shows that Bob sent something in a newer format, and she can update to see it.

### Consequences

* Good, because members on different versions keep working in one pod.
* Good, because what a version can't read is visible to the member.
* Bad, because every pod-tool has to handle records from newer versions.
* Bad, because the version number is only as good as the discipline that bumps it.
* Bad, because a developer who stops reading an older format hides that data from members, and nothing prevents it.

### Validation

The decision holds when two members on different versions of a pod-tool keep working in one pod, the older one marking what it can't show, and a pod-tool reads no data from a version it didn't declare.

### Pros and Cons of the Options

#### Every data record names the version of its format

* Good, because a reader can tell what it is reading.
* Bad, because it needs rules that no code enforces.

#### Records carry no version

* Good, because records are simpler.
* Bad, because a reader can't tell a record it doesn't understand from a broken one.

#### Every member updates first

* Good, because only one version ever writes in a pod.
* Bad, because one member who doesn't update stops everyone else.

### Open Questions

* **How a pod-tool declares the versions it reads.** In its code, or through an interface the engine resolves when it runs, is open.
* **How agreement is tested**, for example with shared test vectors that each version reads.
* **Another implementation.** Whether an app that implements a pod-tool again in another language follows the same rules is open.
* **Versions of vectors.** Vectors are made outside the pod-tools, so a new model has no pod-tool version to raise. What carries a vector's version is open.
  * **Example:** an app update swaps the embedding model while the notes pod-tool stays 1.4.

## DR-5: A record names the version of its data's format, not of its pod-tool

### Context and Problem Statement

A pod-tool's version covers everything that shapes its data: types, serialization formats, materialization and update events (DR-3). Many releases leave what is in the records as it was. A device that reads a record needs to know one thing: whether it can read it.

How does a reader tell from a record whether it can read it?

### Decision Drivers

* A reader tells from the record alone whether it can read it.
* A release that leaves the data as it was changes nothing for those who read its records.

### Considered Options

* A record names the version of the pod-tool that wrote it.
* A record names the version of its data's format.
* A record names both, and only the format version decides.

### Decision Outcome

Chosen option: "A record names the version of its data's format", because that version says whether the record can be read, and a second number that decides nothing is easily taken to decide something.

* **The two versions are separate.** The pod-tool's version describes the pod-tool on a device: what a takeover replaces (DR-3), and what another pod-tool declares it reads (DR-4). The format version describes the data in a record.
* **The pod-tool's developer sets the format version** and writes it into the data the pod-tool hands to the data access layer ([ADR-0022](0022-pod-tools-reach-the-record-store-through-a-data-access-layer.md)). How the layer and the record store hold that data has no part in it.
* **A new kind of data or operation gets a new format version,** so a reader can tell that it is newer rather than broken. Data whose layout didn't change keeps its format version, also when a newer pod-tool writes it.
* **A change of format is a new version of the pod-tool too.** A new version of the pod-tool needn't change any format.
* **Records don't name the pod-tool's version.**

**Example:** Bob, on chat 1.3, writes "vet on Friday". A plain message hasn't changed, so it is format 1, and Alice, on chat 1.2, reads it. Bob then reacts to her message. A reaction is a new kind of operation, so it is format 2, and Alice's chat shows that Bob sent something newer.

### Consequences

* Good, because members on an older version keep reading everything whose format didn't change.
* Good, because a reader decides from the record alone.
* Bad, because records written by a faulty release can't be told apart from others of the same format.
* Bad, because a developer raises the format version separately, and a change made without raising it makes newer data look broken.

### Validation

The decision holds when a data record names a format version and no pod-tool version, and a release that changes no format writes records an older version reads.

### Pros and Cons of the Options

#### A record names the version of the pod-tool that wrote it

* Good, because a record shows which release wrote it.
* Bad, because a reader can't tell from it whether the record can be read.

#### A record names the version of its data's format

* Good, because it says whether the record can be read.
* Bad, because it doesn't show which release wrote the record.

#### A record names both, and only the format version decides

* Good, because a record shows both.
* Bad, because the pod-tool's version in a record decides nothing, and a reader may take it to.
