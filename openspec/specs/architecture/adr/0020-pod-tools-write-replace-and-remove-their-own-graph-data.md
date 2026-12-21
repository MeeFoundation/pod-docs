---
status: proposed
date: 2026-12-21
---
# Pod-tools: the makers of pod data, the drivers of its graph data's lifecycle, and versioned whole

> proofread by Max

This ADR holds the decision records about [pod-tools](../language/pod-tool.md). They were reviewed together. How a pod's data reaches the graph, and who may read which partition, are the graph query engine's records in [ADR-0019](0019-pods-read-through-a-graph-query-engine.md). How a pod-tool's records reach the record store is ADR-0022, the data access layer (MeeFoundation/pod-docs#106).

## Terms

The records below name these components:

* **app**: what a member installs, such as the Android app 1.234 on Alice's phone. It links pod-engine.
* **pod-engine**: the library an app links. It ships the record store, the graph query engine and the pod-tools.
* **graph query engine**: the part of pod-engine that holds the graph and materializes records into it ([ADR-0019](0019-pods-read-through-a-graph-query-engine.md)).

They also use four kinds of data:

| term | what it is | where it lives | syncs |
|---|---|---|---|
| data records | what a pod-tool writes for the pod; the authoritative source of the pod's data | the pod's record store | to every member of the pod |
| graph data | nodes and relations materialized from data records; the only pod data a pod-tool reads | the graph on each device | never; each device materializes its own |
| private records | data that belongs to one member and is kept across that member's devices, such as the vectors used to search texts by meaning | a separate store, apart from the record store | only between the member's own devices |
| tool-private data | data a pod-tool or its materialization keeps for itself and doesn't put in the graph | no store of its own; it can live in memory | never |

Tool-private data may turn out not to be needed.

## DR-1: Pod data comes only from pod-tools

### Context and Problem Statement

A pod's data could come from more than one place: from the pod-tools the members use, or from pod-engine deriving data on its own. Pod-tools and pod-engine also see that data differently. To a pod-tool, the pod's data is what it reads from the graph. To pod-engine, the pod's data is the data records that the record store syncs, and the graph is only a view of them. The two can differ: a record can mark part of its content as deleted, and that content never reaches the graph.

Who makes a pod's data, and what can a pod-tool do with data another pod-tool made?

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
* **A pod-tool is a client of pod-engine and moves no data itself.** It writes its data records through the data access layer (ADR-0022), reads the pod's data from the graph through the graph query engine, and registers with the graph query engine the materialization that turns its data records into graph data. There is no other way into the graph.
* **The pod-tool decides its ontology.** The pod-tool, not the engine, decides which types its data takes. What the materialization needs to know about the ontology can be kept separate from it, so the materialization stays thin.
* **Pod-tools in one pod read each other's graph data.** Each node is marked with the pod-tool that made it, but the mark restricts nothing: any pod-tool in the pod can read it. Pods stay separate, because the engine keeps each reader to its partitions (ADR-0019, DR-3).

**Example:** Alice's notes pod-tool writes the note "flea treatment on the 3rd" as a data record in pod "Ginger". Its materialization writes the note into her graph, marked as the notes pod-tool's. Her calendar pod-tool in the same pod reads the note from the graph and offers a reminder for the 3rd. A pod-tool in her pod "Travel" doesn't see the note.

### Consequences

* Good, because every data record and every node can be traced to the pod-tool that made it.
* Good, because pod-tools in one pod combine their data without any arrangement between them.
* Bad, because anything pod-engine would derive for a pod has to be done by a pod-tool.
* Neutral, because the vectors for search by meaning are made outside any pod-tool today and kept as private records. Whether making them becomes a utility pod-tool that the member never sees is left for later.

### Validation

The decision holds when every data record in a pod's record store was written by a pod-tool, every node in the graph names the pod-tool whose data records it was materialized from, and a pod-tool reads other pod-tools' nodes in its own pod and none from other pods.

### Pros and Cons of the Options

#### Only pod-tools make a pod's data records

* Good, because each data record has one maker, and pod-engine doesn't have to understand any of it.
* Bad, because something pod-engine could derive once has to be derived by a pod-tool instead.

#### Pod-engine also makes data records of its own

* Good, because pod-engine could derive data, such as summaries, without a pod-tool.
* Bad, because data then has two kinds of maker, and pod-engine has to understand what it makes.

## DR-2: Pod-tools write, replace and remove their own graph data, and write it again from the records when it is lost

### Context and Problem Statement

Readers (any consumer of the query API) read pod data through the graph query engine ([ADR-0019](0019-pods-read-through-a-graph-query-engine.md)). Each pod-tool writes its data records to the pod's record store, which syncs among the pod's members. On each device, every update registered in the record store is materialized into the graph: turned into nodes and relations and written through the engine, key by key. A key is the unit that a materialization writes and replaces. The pod-tool chooses its keys: usually one key per item, such as a note, holding every data record written for that item. One update can cover several keys. The graph stays on the device across restarts.

So the graph's data has a lifecycle of its own, alongside the data records' lifecycle:

* It comes in when a data record is materialized.
* It is replaced when the data records behind it change, or when the pod-tool is replaced by another version (DR-3).
* It leaves when:
  - a data record is deleted, which leaves the record's tombstone in the record store;
  - a pod-tool is taken out of a pod or out of the app;
  - the app ships another registry of types.
* It has to survive failures: the app dies in the middle of a write, the disk fills up, power is lost and the graph's file is damaged, or a second process opens the same graph.

The engine knows nothing about the record store (ADR-0019, DR-2). So it can't tell data that is still wanted from data that isn't, or data that was lost from data that was never written. Who drives each step of the lifecycle, what does each failure leave behind, and how does lost data come back?

**Example:** Alice's app replaces its forms pod-tool with a new version. The old version's nodes have to leave every pod's part of the graph. The engine can't see that nobody wants them any more, so unless something removes them, they stay forever.

### Decision Drivers

* The graph is derived. Every node was made from data records the record store still holds, so whatever the graph loses can be made again.
* The engine can't see a pod-tool's data records, so only the pod-tool's side can tell what its part of the graph should hold.
* A rule that guesses wrong is worse than no rule. A rule that removes data it misjudges loses that data, and nothing writes it again.
* A failure must never leave a half-written key. After a crash, a key holds either its new content or its old content, never a mix, so the pod-tool can tell exactly what to write again.
* The pod-tools and the app are our own code. A pod-tool that breaks the lifecycle has a defect to fix in that pod-tool; the engine doesn't handle it.
* Writing a pod-tool's data again is affordable at today's data sizes.

### Considered Options

* The engine manages the lifecycle by its own rules.
* Each pod-tool drives its own data's lifecycle by explicit calls, and the app drives what spans pod-tools.
* Data is migrated between ontology versions in place.

### Decision Outcome

Chosen option: "Each pod-tool drives its own data's lifecycle by explicit calls, and the app drives what spans pod-tools", because only the pod-tool's side sees both its data records and what was written to the graph, and rewriting derived data from its source can't lose anything.

The engine does only what it is told, and every write it accepts either completes fully or doesn't happen at all. The rest of this section follows the data through its life. It leaves out how a member leaving a pod reaches the graph: leaving a pod needs machinery of its own, and doesn't happen all at once.

**Example:** the life of one of Alice's notes on her phone, in the pod "Ginger".

| what happens | who does what | what the graph holds |
|---|---|---|
| Alice writes the note "flea treatment on the 3rd" | the notes pod-tool writes the note's data record; its materialization writes the note's key | the note, about the subject Ginger |
| Alice edits the note | the notes pod-tool writes the edit to the record store; its materialization writes the key again | the edited note, under the same node id |
| an app update brings a new version of the notes pod-tool | the old version is unregistered along with its data; the new one registers and materializes every note from the data records (DR-3) | the same notes, under new node ids, in the new shape |
| the app is killed while 500 notes are being written | nothing at that moment; the engine drops its own unfinished bulk write when the graph next opens | for every key, either all of it or none of it |
| the app starts again | the notes materialization compares its keys with the data records and writes what is missing | all 500 notes |
| Alice deletes the note, the only one about Ginger | the notes pod-tool deletes the data record; its materialization removes the note's key, then the subject Ginger that it wrote | neither |
| the notes pod-tool is taken out of "Ginger" | the notes pod-tool removes all its data in "Ginger" | no notes in "Ginger"; other pods' notes stay |

#### Coming in

* **Graph data comes only from materialized data records.** Every node belongs to one pod-tool and one key, so it can always be traced to the pod-tool whose data records it came from, and that pod-tool can remove it. A subject, the thing claims are about, is a node like any other, written by a pod-tool's materialization.
* **The engine gives every node its id, and nothing stored outside the graph uses that id.** A materialization names each node within its key, and the engine gives the node a random id on the device. The node keeps that id as long as its key holds it, and gets a new one when the graph is rebuilt. Anything kept longer than one read, such as a citation or a saved search result, refers to the node by pod-tool, key and name, and finds it again by them. The id can't come from the data: records sync to every member of the pod, and any member could choose an id that collides with someone else's. For the same reason, it can't be computed from the node's address: every member knows the pod, the pod-tool, the key and the identity, and could compute other members' ids. A data record can also materialize into several nodes, and each needs its own id.

#### Being replaced

* **Writing a key again replaces exactly what the key held.** Its old nodes and relations are removed and the new ones are added. A node that keeps its name keeps its id. Nothing under any other key changes, even if it pointed at a replaced node.
* **Each key carries a revision chosen by the pod-tool**, a marker that changes when the key's data records change. The revision is what repairs materialization: when catching up after a start, the materialization rewrites only the keys whose revision differs from what the data records give.
* **A change of ontology comes with a new version of the pod-tool** (DR-3). The engine doesn't check compatibility. Two pod-tools may declare the same type, and either may write it. The engine enforces none of this; a pod-tool that breaks these rules has a defect for its developer to fix.

#### Leaving

* **The engine collects no garbage.** No engine rule removes anything from the graph. A node stays until the pod-tool that wrote it removes it, even if other nodes still point at it. Every removal is a call made by a pod-tool or by the app.
* **Each way out has one call and one caller.**

  | data leaves because | what is called | by whom |
  |---|---|---|
  | a data record is deleted, or no longer makes a node | the key is written again, or removed | the pod-tool |
  | a pod-tool is taken out of a pod | every key it holds in that pod's partition is removed | the pod-tool |
  | a pod-tool leaves the app, or is replaced by a new version | everything it wrote, in every partition, is cleared in one step, and it is unregistered | the app |
  | the app ships another registry of types | the graph is rebuilt empty, with every pod-tool still registered | the engine, when it opens the graph |

* **Unregistering removes only the registration.** A pod-tool that wants to leave no data behind either removes its keys first, or asks the engine to clear its data and unregister it in one step. A pod-tool that does neither leaves its data behind, and that is a defect in the pod-tool.
* **The record store keeps a tombstone; the graph keeps nothing.** The record store deletes a record by replacing it with a tombstone: the record's content is erased, and what identifies the record stays. The tombstone is never removed, so a device that missed the deletion still ends up in the same state, and the hash chain of the device that wrote the record still leads through it ([ADR-0017](0017-keri-identity-layer.md)). Replacing a claim or an immutable-document means deleting it and writing a new one; a mergeable-document is edited in place. The graph keeps no tombstone: when a record reads as deleted, its materialization removes all of the record's nodes. A deletion can later stop being accepted, for example when it was written by a device that has since been revoked, and the content then comes back; the materialization writes the key again, as it does for any record that arrives. The record store doesn't delete anything yet: the open change `pods-record-deletion` proposes how it will.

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
  | the app dies while a search index is being written | every entry either whole or absent; an index cut short while being created opens empty | the index's owner | the owner adds its entries again |
  | power is lost or the storage fails, and the graph's file is damaged | files the engine can't read | the engine, which reports the graph as unavailable and leaves the files as they are | the app removes the graph and opens a new one; every materialization writes its data again |
  | the graph opens, but some reads fail | the graph as it is | each failing read is reported | open (see Open Questions) |
  | a second process opens the same graph | the first process's graph, unchanged | the engine, which refuses the second open | nothing to repair; when the first process ends, including by a crash, the graph is free again |

* **The engine undoes only its own unfinished work.** It drops an unfinished bulk write, finishes a rebuild it started, and rebuilds the graph when it is opened with another registry. It repairs nothing else, and it never decides that the graph is damaged or out of step with a pod-tool.
* **A pod-tool notices its own losses.** Its materialization compares the keys and revisions the engine holds for it with its data records. It can also mark each run of its materialization as started and completed: a run that started, never completed and is past its timeout means its data is suspect, and that data is written again. (If the data sync engine has sync events, they could trigger these reconciliations, key by key and quickly.)
* **A graph that can't be read is the app's to replace.** The engine reports it and touches nothing. The app decides to remove the graph and open a new one, and the materializations fill it again.
* **Every repair is a rewrite from the data records.** A key, a pod-tool's data or the whole graph, whichever is suspect, is written again from the data records it was made from. Rewriting everything is the repair of last resort, and at today's data sizes it is enough for every case above.

### Consequences

* Good, because the engine has no rule that can guess wrong and remove data.
* Good, because every step of the lifecycle has one caller, so data left behind points to the call that was missed.
* Good, because a crash leaves every key whole, old or new, so catch-up finds exactly what to write again and no reader ever sees a half-written key.
* Good, because every repair is the same operation, rewriting from the data records, which is the normal path and is already tested.
* Bad, because a missed call leaves data in the graph forever. Nothing notices a pod-tool that left without cleaning up.
* Bad, because a repair or a new version rewrites a pod-tool's whole data, and recomputes every vector for texts searched by meaning. That is fine at today's sizes but won't be at every size.
* Bad, because every pod-tool does its own checking, and one that checks nothing keeps what it lost until the whole graph is rebuilt.
* Bad, because a node id can't be stored outside the graph, so everything stored refers to nodes by pod-tool, key and name instead.
* Bad, because "pod-tool left -> data gone" prevents reusing data across pod-tools.

### Validation

The decision holds when the graph query engine's specs state the engine's side and its tests prove it:

* The [storage spec](../../components/mee-pdn/graph-query-engine/storage/spec.md) states that a write cut short is either complete or not done, a search index's entries included; that the engine repairs nothing on its own; that an unreadable graph is reported and left as it is; and that one graph is held by one process.
* The [materialization interface spec](../../components/mee-pdn/graph-query-engine/materialization-interface/spec.md) states that writing or removing a key takes out what the key held and nothing else; that the engine gives every node its id; that registering again checks no compatibility; that the engine collects no garbage and a pod-tool cleans up after itself; and that a failed bulk write falls back to one key at a time.
* The [vector index spec](../../components/mee-pdn/graph-query-engine/vector-index/spec.md) states that an index whose creation was cut short opens empty.

Every scenario in those specs is a test of the engine. The tests of a write cut short kill a real process at a chosen point in the write, then open the graph again and check what is left.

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

#### Data is migrated between ontology versions in place

* Good, because nothing is rewritten from the data records, so a migration costs little.
* Bad, because every pair of versions needs a transformation, written and tested, and the engine has to run code that knows its pod-tools' ontologies.
* Neutral, because it can be added later for a pod-tool whose data is too large to rewrite, without changing the rest of this decision.

### Open Questions

* **Node ids and KERI.** Whether a node id stays random, or becomes "random, but not quite" to fit KERI and self-addressing identifiers, has to be checked against [ADR-0017](0017-keri-identity-layer.md).
* **Links that outlive a rebuild.** When Alice sends Bob a link to a note, the link needs a name that is the same on every device. Whether that name is the node's pod-tool, key and name, or an ontology URI, and who resolves it, is open.
* **Who may write under a key.** A member who writes a record under another member's key writes into the same node, because a materialization merges every record under a key. Whether a pod-tool's keys belong to one author is up to each pod-tool today, and no rule covers it.
* **Run markers.** Is marking a run as started and completed up to each pod-tool, or a shared mechanism in the app? Where is the marker kept, and what timeout makes a run suspect?
* **Registry changes that keep data.** Today, another registry rebuilds the whole graph. Keeping the nodes whose types the new registry still has would make app updates cheaper, at the cost of deciding what happens to the rest.
* **A write that fails for a reason other than its data.** When a key's write fails, the engine tries each of its nodes on its own and writes the key without the ones that fail. That is right for a value the database refuses. A full disk takes the same path, and depending on when it happens, the key can end up holding less than before, marked to be written in full next time. Whether the engine should tell a full disk apart from a refused value, and refuse the whole write instead, is open. This was found by reading the engine's code and hasn't been tested.
* **Partial damage.** A graph that opens but fails some reads reports each failing read. Whether the app should treat repeated failures as a sign to rebuild the graph, and after how many, is open.

## DR-3: A pod-tool is versioned as a whole, and a new version materializes its data from scratch

### Context and Problem Statement

An app update can bring a new version of a pod-tool, with a new ontology, a new materialization, or both. The pod-tool's data records were written by the old version, on this device and on every other member's, and keep arriving from members who haven't updated yet. Its graph data was written by the old materialization. The old version may also have kept tool-private data.

So more than one version of a pod-tool reads and writes the same pod at the same time. Alice runs version 1 of the app and Bob runs version 2. Both write to the same pod, and each reads what the other wrote. An app written in another language may implement the pod-tool again. All of these implementations have to read the pod's records the same way. Otherwise the note Alice edits reads differently to Bob.

"The same way" means that members see the same content, not that every implementation builds it identically. If Alice's version 1 builds a word as `concat(h, ol, i, day)` and Bob's version 2 builds it as `concat(ho, li, da, y)`, both show "holiday", and the two are in agreement. Below, "reads the same" has this meaning.

How does a new version of a pod-tool take over from the old one, and how do versions that run side by side in one pod stay in agreement?

### Decision Drivers

* Every member reads a pod's content the same way, whichever version of a pod-tool they run.
* A new version must not depend on the old version's graph data being right for it.
* The record store's data is the source, and anything derived from it can be made again.
* Rewriting a pod-tool's data from its records is affordable at today's data sizes (DR-2).
* The graph query engine needs to know which pod-tools, and which versions of them, it has, to register their materializations and to grant them partitions (ADR-0019, DR-3).

### Considered Options

* A new version replaces the old one as a whole: the old one leaves the registry along with its graph data, and the new one materializes everything from the data records.
* A compatible version keeps the old graph data and rewrites it in the new shape; an incompatible one registers as a different pod-tool.
* Each version ships a migration of the graph data from the version before it.

### Decision Outcome

Chosen option: "A new version replaces the old one as a whole", because it is the same operation as every repair in DR-2, rewriting from the data records, and asks nothing of a version beyond reading the data records.

* **The graph query engine keeps a registry of its clients.** A pod-tool registers there under its kind and version, with its materialization, and the registry holds the partitions it is granted (ADR-0019, DR-3).
* **One pod-tool of each kind at a time.** A pod-tool has a kind, such as `chat` or `notes`. The app gives its members no choice between two pod-tools of one kind: not two chats, and not two versions of one chat. The registry holds one pod-tool of each kind. Chat 2 can't register while chat 1 is registered, and it can register once chat 1 has left. The engine doesn't enforce any order of versions; it only needs the kind's place to be free. Any mix of versions of different kinds is allowed: notes 1 with chat 2, but never chat 1 with chat 2.
* **On an update, the old version leaves and the new one comes in.** The old version is unregistered and everything it wrote to the graph is cleared. The new version registers and materializes its part of the graph from scratch, from the data records, with its own materialization and ontology.
* **The record store's format doesn't depend on a pod-tool's version.** How data records are stored is up to the data access layer (ADR-0022); changing that is separate from versioning a pod-tool.
* **Tool-private data is rebuilt, not migrated.** A new version drops the old version's tool-private data and computes its own from the data records.

**Example:** Alice's app updates the forms pod-tool from 1.2 to 1.3. On her phone, forms 1.2 is unregistered and its nodes leave every pod's part of the graph; forms 1.3 registers and materializes every form in every pod from the data records. Bob's laptop still runs forms 1.2, and his new forms reach Alice's phone as data records, which forms 1.3 materializes like any others.

**This decision covers only the takeover on one device.** How versions that run side by side in one pod stay in agreement is open (see Open Questions). For example, Alice on notes 2 and Bob on notes 1 edit the note "Trip" at the same time, and both devices have to show "Hello brave world", with "world" in bold. If notes 2 stores the bold mark in a way notes 1 doesn't know, what Bob's laptop shows is not decided yet.

### Consequences

* Good, because a version needs no migration code, and an update takes the same path as a repair.
* Good, because after an update the graph holds what the new version makes of the data records, whatever the old version left.
* Bad, because every update rewrites the pod-tool's whole data, and recomputes every vector for its texts searched by meaning.
* Bad, because a new version must read every data record an older version wrote, and keep reading them while some members still run the older version.
* Bad, because members on different versions run different implementations against the same records, and nothing decided here keeps them in agreement.

### Validation

The decision holds when, after an update, the graph holds nothing the old version wrote, the new version's part of the graph matches what it materializes from the same data records on a fresh device, and the client registry holds only the new version. The engine refuses to register a pod-tool of a kind that is already registered, and accepts it once the first one has left. Agreement between versions can't be validated until the open question below is decided.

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

* **Private records of an older version.** What happens to the private records an older version wrote, such as vectors made for its texts, is open.
* **Keeping versions in agreement.** Several versions of a pod-tool read and write one pod at the same time. Open questions:
  * What a version does with a record, or part of one, written by a newer version it doesn't understand: keep it untouched, show what it can, or stop writing to the pod.
  * Whether a data record names the version it was written under.
  * How long a newer version keeps reading records that older versions wrote.
  * How agreement between versions is tested, for example with shared test vectors that each version reads.
  * Whether the same answers apply to an app that implements the pod-tool again in another language.
* **How a pod-tool proves which version it is.** A pod-tool identifies itself by its name and version, which proves nothing. Whether the registry holds an identity and a hash of each version, shipped with the app, is open.
