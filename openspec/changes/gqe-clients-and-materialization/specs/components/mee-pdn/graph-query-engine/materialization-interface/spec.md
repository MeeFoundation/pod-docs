## RENAMED Requirements

- FROM: `### Requirement: A client writes a key at a time, and the engine calls no client`
- TO: `### Requirement: A client writes a key at a time`

## REMOVED Requirements

### Requirement: A client registers before it writes

**Reason**: a registration now carries a version, and registering a kind again with another ontology is refused rather than replacing it (ADR-0020, DR-3). The scenario "A kind registered again with another ontology keeps its zone" goes with it.

**Migration**: register with a version; on an update, clear and unregister the old version, then register the new one.

## MODIFIED Requirements

### Requirement: A client writes a key at a time

A client SHALL write its data under keys of its own choosing, one zone at a time. A write of a key SHALL replace everything that key held in the zone with the nodes and relations written, and removing a key SHALL take out everything it held. Replacing or removing a key SHALL take out its nodes, their values and its relations, and nothing else: a node under another key stays, whatever led to it or was about it. A reader SHALL see a key as it was before a write or as it is after, never part of each. A key written with the same nodes and relations it holds SHALL change nothing. The engine SHALL NOT change a zone except by a write to it, and SHALL NOT read a record or a client's state.

**Example:** the notes pod-tool in the partition of "Ginger" writes each change as it has it.

| step | the pod-tool writes | the zone holds |
|---|---|---|
| Alice writes "vet on Friday" and "wet food at 07:30" | `n1` and `n2`, one node each | `n1` "vet on Friday", `n2` "wet food at 07:30" |
| Alice edits `n1` to "vet on Saturday" | `n1`, its new node | `n1` "vet on Saturday", `n2` "wet food at 07:30" |
| Bob's deletion of `n2` reaches Alice's phone | the removal of `n2` | `n1` "vet on Saturday" |

#### Scenario: A key written again is replaced whole

- **WHEN** a key whose node relates to another node is written again with the node holding a new value and no relation
- **THEN** the zone holds the node with its new value, and the relation is gone

#### Scenario: A removed key takes out what it held

- **WHEN** a client removes a key
- **THEN** the zone holds nothing for that key, and everything else in it stays

#### Scenario: The same write twice changes nothing

- **WHEN** a client writes a key with the nodes and relations it already holds
- **THEN** nothing is added, replaced or taken out

### Requirement: A client reads what its zone holds

The keys a zone holds SHALL be read by naming its kind and its partition, each key with the revision it was written with, where it was written with one, and no key of another zone. A revision is the client's own string, and the engine stores it as given and gives it no meaning. The engine authenticates no caller: a `Client` is held to its name and its grant, and whoever holds the `Graph` is held to neither and reads any zone by naming its kind. A key of which the engine stored less than was written, because a part did not fit or the database refused it, SHALL keep no revision, so a client comparing revisions writes it again. The graph is kept across restarts ([storage](../storage/spec.md)), so this is how a client brings its zone in step with its data after a start: it writes the keys whose revision moved, and removes the keys it no longer holds.

**Example:** after a restart, the notes pod-tool of "Ginger" holds `n1` at revision 4 and `n3` at revision 1. The graph holds `n1` at revision 3 and `n2` at revision 2. The pod-tool writes `n1` and `n3`, and removes `n2`.

#### Scenario: A client reads its keys and their revisions

- **WHEN** a client writes the keys `n1` at revision 3 and `n2` at revision 2 into a partition, and another client writes `m1` into the same partition
- **THEN** the first client reads `n1` at 3 and `n2` at 2, and no `m1`

#### Scenario: A partly written key has no revision

- **WHEN** a client writes `n1` at revision 4 holding one node that fits and one of a type its ontology does not declare
- **THEN** `n1` holds the fitting node and reads with no revision

### Requirement: Partitions are the application's

Every write SHALL name the partition it is in, and the engine SHALL give a partition no meaning beyond keeping it apart from the others: it does no sync and knows no members. What partitions stand for is the application's: a pod each, a person's private data, or one partition for everything. The engine's interface MAY call its partitions pods. The unit of access is the partition: the engine SHALL hold which partitions each client is granted and keep the client to them, and SHALL have no access rule on a node or a zone. Data some readers may not read SHALL be written to a partition they are not granted, or not written to the graph at all. The same key and name in two partitions SHALL be two nodes.

**Example:** the app gives each pod a partition of its own, and grants the chat pod-tool the partitions of the pods Alice is in. The product has no direct messages, so no node of a pod is for some of its members alone ([why](https://github.com/MeeFoundation/elepod-ontologies/blob/main/notes/2026-11-27-no-direct-messages.md)); data that were would go into a partition of its own, granted only to the clients made for it. A pod-tool that keeps some of its data from the pod's other pod-tools does not write it to the graph.

#### Scenario: The same name in two partitions is two nodes

- **WHEN** a client writes a node `n1` into the partitions `a` and `b` of one graph
- **THEN** each partition reads its own `n1`, and removing the key of `n1` in `a` leaves `b`'s

### Requirement: A client clears up after itself, and the engine collects no garbage

The engine SHALL take nothing out of the graph by a rule of its own: a node SHALL stay until the client that wrote it takes it out, whatever other nodes still lead to it or are about it. A client SHALL take out what it wrote by writing a key again, by removing a key, or by clearing everything it wrote. Unregistering a client SHALL drop its registration and its materialization alone, and what it wrote SHALL stay until it is removed. Clearing and unregistering a client SHALL take out everything it and the kinds registered under it (`info:subjects` under `info`) wrote, in every partition, and drop their registrations and materializations, in one transaction; what other clients wrote SHALL stay, their relations and claims into its zones included. Removing a partition SHALL take out, in one call, everything in it: its entries in every [vector index](../vector-index/spec.md), open or not, and every client's zone of the graph; every client SHALL stay registered. The indexes go first and the graph last, so a partition the graph holds stays named by it until the removal has finished, and a call that failed or was cut short is made again. The graph SHALL name the partitions it holds anything in, so the application finds those it no longer needs. Every removal is a call that a client or the application makes: a client that leaves calls the engine to say so, and the engine SHALL NOT find out by itself that a client has left.

**Example:** Alice's app drops its medication pod-tool, the notes pod-tool takes out what it wrote one key at a time, and Alice leaves the pod "Travel".

| who calls what | the graph |
|---|---|
| the app calls `clear_and_unregister("meds")` | holds no medication record in any partition; the notes stay, and so does the subject Ginger the notes pod-tool wrote |
| the notes pod-tool removes each of its keys, then calls `unregister("notes")` | holds no note, and no registration of `notes` |
| the app removes the partition of "Travel" | holds nothing of "Travel", and no vector index does; "Ginger" and every registration stay |

#### Scenario: A client cleared and unregistered leaves nothing anywhere

- **WHEN** `meds` has written into "Ginger" and "Travel", `notes` into "Ginger", `pets` the subjects of "Ginger", and `meds` is cleared and unregistered
- **THEN** no medication record is read in either partition, the notes and the subjects are, the graph names "Ginger" alone, and a write from `meds` is refused

#### Scenario: An unregistered client leaves what it did not remove

- **WHEN** `notes` removes its keys and unregisters, and `meds` unregisters with its keys still written
- **THEN** no note is read, the medication records are, and clearing `meds` takes them out

#### Scenario: A subject stays until its client removes it

- **WHEN** the only claim about Ginger is removed
- **THEN** the subject Ginger is still found, with no claim about it, and it is gone once the client that wrote it removes its key

#### Scenario: A removed partition leaves nothing

- **WHEN** the graph holds "Ginger" and "Travel", an open vector index and a closed one each hold entries of both, and the partition of "Ginger" is removed
- **THEN** the graph names "Travel" alone, "Ginger" holds no node or key, both indexes hold the entries of "Travel" alone, "Travel" reads as before, and `notes` writes into "Ginger" again with no new registration

#### Scenario: An index never finished does not stop a removal

- **WHEN** the app was killed while an index was being made, and a partition is removed
- **THEN** the removal succeeds, and the index opens empty

#### Scenario: Clearing a client takes out the kinds under it

- **WHEN** `info`, `info:subjects` and `infobook` are registered and hold keys in "Ginger", and `info` is cleared and unregistered
- **THEN** `info` and `info:subjects` hold no key and no registration, and `infobook` keeps both

## ADDED Requirements

### Requirement: A client registers its version before it writes

A client SHALL register with a graph before it writes to it, with its kind, its version and its ontology. Its kind tells it apart from every other client of that graph and names its zone in every partition. Its ontology is the types its zones hold, each marked embeddable or not, and the relations its zones hold, each with its name, the type it leads from and the type it leads to. A registration SHALL hold for the graph it was made with alone. Registering a kind again with the version and ontology it holds SHALL change nothing, so a restart is not an update. Any other registration of a registered kind SHALL be refused with an error that names the version held. A new version takes over by the old one leaving, with its data, and the new one registering. The engine SHALL refuse a write from a kind that is not registered. A reader SHALL be told the version and ontology of every client registered with the graph.

**Example:** `forms` 1.2 is registered in Alice's graph. After an update, `forms` 1.3 registers and is refused. The app clears and unregisters `forms`, registers 1.3, and forms 1.3 writes every form again.

#### Scenario: A client registered while the app runs is read like any other

- **WHEN** a pod-tool the engine was not built with registers as `notes`, and writes the note "Ginger's flea treatment is due on the 3rd" into the partition of "Ginger"
- **THEN** a reader of that partition finds the note beside the data of the other clients, with nothing in the reader written for that pod-tool

#### Scenario: A reader is told every registered client's ontology

- **WHEN** two clients have registered with Alice's graph, and a reader of the partition of "Ginger" asks for the ontologies
- **THEN** it is told both, with their versions, types and relations

#### Scenario: The same version registered again changes nothing

- **WHEN** `meds` 1.0 has written 3 keys, and registers 1.0 with the same ontology, in this run or after a restart
- **THEN** nothing changes and `meds` still holds its 3 keys

#### Scenario: Another version waits for the old one to leave

- **WHEN** `meds` 1.0 is registered, and `meds` 1.1 registers
- **THEN** it is refused, naming 1.0; after `meds` is cleared and unregistered, 1.1 registers and its zone holds nothing

#### Scenario: A write from an unregistered kind is refused

- **WHEN** code that has not registered writes a node as the kind `meds`
- **THEN** the write is refused, and the graph holds nothing of it

### Requirement: The engine calls the materializations registered for an event

A client MAY register a materialization for event types. An event names its type and a partition. It is a notice to the engine that something changed, and is unrelated to a pod's membership events. When events are delivered to the engine, it SHALL call every materialization registered for one of their types, once for each partition those events name that its client is granted, with those events and a `Client` of the materialization's kind, limited to that partition ([queries](../queries/spec.md)). It SHALL call none for an event of a type nothing registered for. A materialization that fails SHALL NOT keep the others from being called, and its failure SHALL be returned to whoever delivered the events. The engine SHALL run one materialization at a time for each client and partition, so an older read of the client's data never writes over a newer one. A call that comes while a run for the same client and partition goes on waits for it. All the calls that wait share one next run, which is given their events and whose result each of them gets. A call for another client or partition does not wait. A materialization SHALL deliver no event, and the `Client` it is given refuses one, since two materializations that deliver to each other would wait for each other for ever. Unregistering a client SHALL drop its materialization. The engine SHALL NOT know where an event comes from: a record store's adapter delivers one when records arrive, and a client delivers one after a write of its own.

**Example:** Bob's note reaches Alice's phone. The app delivers `records-changed` for the pod "Ginger", and the engine calls the materializations of notes, chat and Info for "Ginger". Deliveries that come while notes still materializes "Ginger" call notes once more, after that run returns.

#### Scenario: An event calls the materializations of its type

- **WHEN** `notes` registers for `records-changed` and `notes-changed`, `chat` for `records-changed` and `chat-changed`, and `chat-changed` for "Ginger" is delivered
- **THEN** chat's materialization is called for "Ginger" alone, and notes' is not

#### Scenario: A materialization reaches its partition alone

- **WHEN** a client granted "Ginger" and "Travel" materializes "Ginger", counts notes naming no partition and writes into "Travel"
- **THEN** it counts those of "Ginger" alone, and the write is refused

#### Scenario: One client's runs of one partition do not overlap

- **WHEN** `chat`'s materialization of "Ginger" is running and `records-changed` for "Ginger" is delivered again
- **THEN** the second run starts after the first returns, while a run for "Travel" starts without waiting

#### Scenario: Deliveries during a run give one next run

- **WHEN** `chat`'s materialization of "Ginger" is running and 4 more deliveries for "Ginger" come
- **THEN** one more run starts after the first returns, is given their events, and each of the 4 deliveries gets its result

#### Scenario: A materialization delivers nothing

- **WHEN** a materialization delivers an event through the `Client` it is given
- **THEN** the delivery is refused, and nothing is called

#### Scenario: One failure does not stop the others

- **WHEN** two materializations listen for one event and the first fails
- **THEN** the second is called, and the delivery returns the first's error

#### Scenario: An unregistered client is not called

- **WHEN** `chat` is unregistered and `records-changed` is delivered
- **THEN** no materialization of `chat` runs

### Requirement: A client writes and announces only within its grant

A `Client` SHALL write and remove keys only of the zones of its own name, which are its kind and the kinds under it (`info`, `info:subjects`), and only in partitions it is granted, and SHALL deliver events only for partitions it is granted. Anything else SHALL be refused with a permission error, and change nothing. Once a grant is taken back, no write of that client SHALL land in the partition: a write under way is done before the revocation returns, and one that waits behind it is refused. The `Client` a materialization is given SHALL write only while the registration it was made for stands, so a run that goes on after its kind is unregistered writes nothing, even where the kind has registered again.

**Example:** the chat pod-tool is granted "Ginger". Its write into "Ginger" lands; its write into "Taxes", or into the zone `notes`, is refused.

#### Scenario: A write outside the grant is refused

- **WHEN** a client granted "Ginger" writes into "Travel"
- **THEN** it gets a permission error and "Travel" holds nothing of it

#### Scenario: Nothing is written after a revocation

- **WHEN** a client writes into "Ginger" after its grant has been revoked
- **THEN** it gets a permission error, and "Ginger" holds what it held

#### Scenario: A run of a registration that was left writes nothing

- **WHEN** `notes` unregisters and registers again while its materialization runs, and that run then writes
- **THEN** the write is refused, and the zone holds nothing of it
