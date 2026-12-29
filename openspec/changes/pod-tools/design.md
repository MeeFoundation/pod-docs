# Design: pod-tools

> Created by Claude; not proofread yet.

## Context

The record store keeps a pod's records, and the pods service hands them out with their writers and no meaning ([pdn-node pods](../../specs/components/mee-pdn/pdn-node/pods/spec.md)). The graph query engine holds what pod-tools reflect into it and reads no record ([ADR-0019](../../specs/architecture/adr/0019-pods-read-through-a-graph-query-engine.md)). [ADR-0023](../../specs/architecture/adr/0023-pod-tools-that-apps-share-ship-in-pod-engine.md) puts the pod-tools that apps share into pod-engine, between the two. Two of them exist already, each inside an application: notes, as a mergeable-document format with a written specification and shared test vectors, and Info, as claims written into the record store and reflected into the graph by an application's own catch-up.

## Goals / Non-Goals

**Goals:**

- One crate that any host links, with notes, Info and chat, and the reading of mergeable-documents they rest on.
- Every pod-tool's content reflected into the graph, so a host's screens read it from there alone.
- The note format read and written byte for byte as the existing implementation does, held to it by the shared vectors.
- Info's claims on the record store's claim kind, reflected into the graph by Info itself.

**Non-Goals:**

- A change to the record store or the pods service. What the graph query engine needs for the pod-tools is the change `gqe-clients-and-materialization`.
- A merge for content other than notes and chat, a bound on a note's or a chat's history, and deletion.
- How chat messages travel faster than the record store's sync, and notifications (open questions of ADR-0024, chat, kept with the assistant work in [pod-docs#112](https://github.com/MeeFoundation/pod-docs/pull/112)).
- Anything a person or a model sees.

## Decisions

### D1: One crate, reaching the record store through the host and a data access layer

`crates/pod-tools` holds the four capabilities as modules: `mergeable`, `notes`, `info` and `chat`. It reaches a pod's record store through the `Records` trait: one identity's access to one pod, which names that identity and offers place, append, read, operations and list. The host implements it over the runtime's pods service, or over whatever store it has. The crate depends on `pdn-types`, for the record kinds and references, and on the graph query engine. Its tests implement the trait over a real runtime.

Between the pod-tools and `Records` sits a stand-in for the data access layer (`DataAccess`, [ADR-0022](../../specs/architecture/adr/0022-pod-tools-reach-the-record-store-through-a-data-access-layer.md)). A pod-tool hands it documents, values and chat messages, and it passes each to the record store in today's layout. It adds the level of indirection the real layer needs and nothing else.

**Example:** on Alice's phone the host implements `Records` for Alice in pod "Ginger" by naming Alice and calling five methods of `PodsService`: `put_record`, `append_op`, `read`, `read_ops` and `list_records`. A test does the same in about 50 lines (`tests/common/mod.rs`).

**Rejected alternatives:**

- The crate calls the runtime's pods service itself.
  - **Cons:** every host that links the crate builds the runtime, and a host with records elsewhere, such as an application's own prototype store, cannot use it.
- A crate per pod-tool.
  - **Cons:** four components in one change, and the reading of mergeable-documents split from the formats that use it.

### D2: A document is of a format by its placer's header

A pod-tool finds its documents among every mergeable-document of the pod by their operations: a document is of a format when its placer wrote a header of that format, and the first such header in the store's order is the document's. Every other operation that decodes is the document's, with its writer, in the store's order. A header by another member, a second header and an operation off the format are counted as malformed. Finding a format's documents reads every operation of every mergeable-document in the pod, since the store labels a record by its kind alone.

**Example:** Bob appends a note header to Alice's shopping list, a mergeable-document of another format. Every reader still reads the list as no note, since Alice, its placer, wrote no note header; Bob cannot turn another member's document into a note.

**Rejected alternatives:**

- Any member's first header marks the document.
  - **Cons:** any member could turn another application's document into a note.
- A record kind of its own for each format.
  - **Cons:** a change to the record store, which ADR-0023 keeps free of formats.

### D3: A note is a causal tree of characters, ordered by Lamport clocks

A note's text is the fold of its batches, as the notes capability states: each character a node hung after the character it was typed after, children newest first by Lamport, batch id and step, deleted characters hidden and kept, each attribute of each character a register the newest step wins. Each operation carries what it depends on: an insert names its parent, a span names its characters, and a step whose parent is not held stays unseen until it is. No wall clock orders anything. A batch's id starts with 8 bytes of the hash of its writer's `PdnId`, and a batch under another's is not read, so no member can take another's batch out by reusing its id. The fold merges spans before it takes them apart into characters, so its cost grows with the note's operations and characters. The bytes are the existing implementation's, version 2, and `tests/vectors/notes.txt` holds the shared vectors every implementation reads alike; the rule on a batch's id is new to that implementation (Migration Plan). This is a throwaway prototype, not the full notes: the platform's mergeable-documents are expected to use Automerge.

**Example:** Alice and Bob each type at the end of "Hello" while offline, Alice " world" and Bob " there". Each person's run stays whole, since each of their characters hangs after their own previous one, and the two runs sort as blocks: every reader shows "Hello there world" or "Hello world there", the same on every device, by which run has the greater Lamport and batch id.

**Rejected alternatives:**

- An existing CRDT library, such as Automerge, yrs or Loro.
  - **Pros:** a proven merge with documented semantics.
  - **Cons:** its change format is not the note format, so the existing implementation would have to move to the same library to read what the crate writes; a new dependency under the supply-chain rules. Both weigh for a prototype, and neither says what the platform's mergeable-documents use.
- An order by the writers' clocks.
  - **Cons:** a clock minutes behind puts its edits in the wrong place, and two clocks that disagree put one edit in two places.

### D4: The merge runs in the pod-tool on every reader

The fold runs in the notes pod-tool, on each reader, from the operations the reader holds and the batches it has written but not read back yet. The layers below stay as they are: the pods service hands out operations, and the crate folds them. A note keeps every operation for as long as the pod lives.

**Example:** Alice's phone holds 120 batches of the note "Trip" and has 1 more she typed a second ago that has not come back from the store. The notes pod-tool folds the 121, and Alice sees her own typing at once.

**Rejected alternatives:**

- The pods service, or pdn-layer, merges and hands out a document's state.
  - **Cons:** the layers that sync records learn every format, against ADR-0023.

### D5: Info's claim is a record of the claim kind

Info places each claim as one record of the record store's claim kind, which is placed once, as a claim is made once. The payload is a JSON object marked `info/1`, holding the claim's id, its subject, its type, its value, and its time and device as the writer gives them, since the pods service hands out a record's writer and payload alone. The writer is the record's member, which the store sets, so a claim cannot say another member made it. A claim record of another format is left alone.

**Example:** Alice's claim that Ginger takes Clavamox is one claim record under Alice's name, about 300 bytes, well under the 1,048,576 a claim takes on a phone.

**Rejected alternatives:**

- An immutable-document wrapped in an envelope of the application's, as the existing implementation stores it.
  - **Cons:** an application's workaround moves into pod-engine, and a claim then reads as some other kind of record.

### D6: Info reflects its own claims

Info materializes its claims and their subjects itself: every claim of Info's the pod holds into its zone, `info`, each under its issuer and id, of one member's records under one id the first standing, and every subject into a zone of its own, `info:subjects`, as its newest claim names it. A key's revision is the record it stands on, so a key already written is not written again, and a key no record stands for is removed. The version Info registers names the host's types. `Info::make` places a claim, announces it and reads it back, so its writer reads it at once. When the host announces that records arrived is the host's.

**Example:** Bob's phone receives Alice's claim. When Bob's host delivers `records-changed` for the pod, the engine calls Info's materialization, which reads the pod's claim records, finds one whose record its zone does not hold yet, and writes it with its subject; the claims already written are left as they are.

**Rejected alternatives:**

- The application's catch-up, shared by all its pod-tools, keeps writing Info's zone.
  - **Cons:** Info's reflection then depends on code outside pod-engine, and every host has to carry it.

### D7: What stays with the host

Notes and chat decide the types they write (`app:Note:v1`, `app:Message:v1`), which the host's ontology defines; which types a claim carries stays the member's data, so the host names them for Info (`Types`). The host grants each pod-tool the pods it may reach, implements `Pods` so a materialization can read a pod's records, and delivers `records-changed` when records arrive. It decides when a batch goes out beyond its being due, retries a failed write, and builds its screens and its tools for a model over the typed interface, reading what it shows from the graph.

**Example:** pod-agent passes the `mee:` entity types with fields and `mee:Subject:v1` to Info, grants the three pod-tools every pod it holds, delivers `records-changed` for each pod once a second, and its screens read a chat window, the notes and the claims from the graph alone.

**Rejected alternatives:**

- The crate carries an ontology, or a note's and a message's types.
  - **Cons:** pod-engine takes on an app's types, which the graph query engine keeps out too.
- A note stays out of the graph, read by the host from its records.
  - **Cons:** a host's screens then read notes through the records and everything else through the graph, and a reader of the graph, a model or a search, never sees a note.

### D8: Chat is messages appended to chat documents

A pod's chat is every message of every chat document the pod holds. This is a throwaway prototype, not the full chat. A chat's data is the pod's rather than any one member's; until the data access layer has a type for it, a chat document sits under the name of the member who placed it, and who may change or delete what in it is not defined. A chat document is a mergeable-document whose placer wrote the chat header, version 1, so D2 finds chat documents as it finds notes. A message is one operation: a random id, the writer's clock, an optional message it answers, and its text. A member sends by appending to the chat document with the oldest header, and places one only where the pod holds none. Chat's catch-up writes each message as a key of its own in chat's zone, under its document's key, its writer and its id, with a digest of the message as its revision, so a send writes only its own message. Of one writer's messages under one id the first in the store's order stands, whichever reached a device first. A screen reads a window of the graph's messages, newest first by the writers' clocks and returned oldest first (`Chat::window`), over the graph query engine's pages.

**Example:** Bob, offline, places a chat document and writes "from Bob" at 10:00:01; Alice, offline, places another and writes "from Alice" at 10:00:02. Once both documents reach both devices, each catch-up writes two keys, and a window of 10 on either device reads "from Bob", then "from Alice".

**Rejected alternatives:**

- One key per chat document, written again whole whenever the document grows.
  - **Cons:** every send rewrites the whole chat while holding the graph's write lock, and reads wait behind it: in the chat load test, at about 5,000 messages on a PC, reading the newest 50 took about 1.5 minutes.
- One record per message, of the claim kind.
  - **Cons:** a claim is a statement about a subject, placed once; a long chat becomes thousands of records, each listed on every catch-up.
- Order messages by a Lamport clock, as a note orders characters.
  - **Pros:** no device's clock can misplace a message.
  - **Cons:** a window then cannot be read as a page of the graph ordered by time; it is a question for the chat's next version.
- Merge concurrent chat documents into one by moving messages.
  - **Cons:** a write that rewrites what another member wrote, for nothing a reader needs: reading both documents as one already loses nothing.

### D9: The engine materializes each pod-tool, and a newer version's records are counted

Each pod-tool registers its version and its materialization with the graph query engine (the change `gqe-clients-and-materialization`). The engine calls it on the pod-tool's own event after a write and on `records-changed` when records arrive, one run at a time for each pod-tool and pod, and the calls that wait for a run share the next one. A materialization reads the keys its zone holds before it reads the records, and removes the keys no record stands for. A record or operation of a newer version of a format is counted per pod, so the host can say so, rather than counted as malformed, and a newer header counts every operation of its document. A write of its own whose record is written and that the graph does not show answers that it is written (`Unshown`), so the host does not write it again. The graph holds at most 64 KiB of a message and 256 KiB of a note, and a claim's value at most 64 KiB.

**Example:** Alice's phone receives Bob's messages while her own app is a version behind his. The app delivers `records-changed`, the engine calls chat once for the pod, her window shows the messages she can read, and chat counts 1 newer operation for the pod.

**Rejected alternatives:**

- Each pod-tool catches up when the host calls it.
  - **Cons:** what writes the graph is then spread over every host, against ADR-0019, DR-2.

### D10: A save names the text it started from

A host hands notes a whole new text together with the text the editor started from. Where the note no longer reads that, nothing is written and the host gets the note as it reads now, so the member chooses what to do. The crate supports writing over it, by saving again from the current text, and keeping both, by placing a second note; a merge of the member's text into the current one is not offered. A text longer than the graph holds is not saved. A note already longer, which two members' edits merged can make, is saved only from all of it (`Notes::whole_text`), so it can be shortened.

**Example:** Alice has "Trip" open while Bob adds a word. When she presses Save, her app says that the note changed while she was editing and offers to write over it, to save hers as a second note, or to discard her text.

**Rejected alternatives:**

- The difference is taken against the note as it reads at the save.
  - **Cons:** everything that arrived while the member typed reads as deleted by them, with no warning.
- The difference is taken against the text the editor started from and merged by the fold.
  - **Pros:** nobody is asked anything.
  - **Cons:** it needs the characters of the old text, which the graph does not hold, and a text two people rewrote at once reads as neither meant it.

## Operating conditions

- **Several devices of one member**: each writes under the member's name with its own author; a note's batches carry random ids, so two devices' batches never collide, and the fold takes them as any two writers'.
- **An unstable connection**: a batch whose parent has not arrived stays unseen until it does; a claim, a note's batch or a message another member wrote is reflected when it arrives and its pod-tool catches up. Two members who start the chat while apart each place a chat document, and both read as one chat once they meet.
- **Clocks that disagree**: a note's order uses no clock. Of one member's records under one claim id, the one with the earlier time stands; another member's clock decides nothing about it. A chat's messages are ordered by their writers' clocks, so a message from a device whose clock is behind shows earlier than it was sent.
- **A restart**: nothing is kept in memory but the batch being typed, which the host writes before it quits, and the counts of newer records, found again by the next materialization; grants and materializations are registered again at start.
- **A membership that moves**: the record store keeps a departed member's operations and claims, and the pod-tools read them as any other.
- **A full disk**: a write the record store refuses writes nothing. Where the record is written and the graph cannot write, the call answers `Unshown`, and a later materialization shows the record.
- **Several identities on one node**: `Records` and `Pods` serve one identity, so a host opens a graph for each, and one identity's graph holds only what that identity reads.
- **A device linked later**: its graph starts empty, and each pod-tool builds its zone from the pod's records when the host delivers `records-changed`. It is the longest run a device makes.

## Risks / Trade-offs

- Every catch-up of notes and of chat reads every operation of every mergeable-document in the pod, and every catch-up of Info reads every claim record. Fine for hundreds of each; thousands will show, and a chat grows to thousands first. In the chat load test, on a PC at 10,000 messages a send takes about 2 s and a catch-up with nothing new 1.0 s. On a phone a send takes 11 s at 4,000 to 5,000 messages and 15 s past 5,000, and a catch-up with nothing new 25 s at 6,000, against the chat requirement that new messages appear within seconds. These were measured before runs of one pod-tool in one pod were made to wait for each other.
- A send waits for a run of chat in the same pod that is already going, then for the next one, which every waiting call shares, so on a phone with a long chat it can take up to one catch-up longer than the figures above. Reading only what was added since the last run is the fix for both (tasks, section 6).
- Each chat message is an operation of its own, so an entry of its own in the record store. [ADR-0022](../../specs/architecture/adr/0022-pod-tools-reach-the-record-store-through-a-data-access-layer.md) and the chat ADR ask for messages in compressed batches, which needs the data access layer's chat archive: a chat of 10,000 messages is 10,001 entries here, and about 50 in batches of 200.
- A message shows on another device only after the record store's sync and that device's next materialization: about a second after the records arrive when the host delivers events every second.
- A host that calls a pod-tool's catch-up itself, beside the engine, runs outside the one-at-a-time order, and an older read can then write over a newer one.
- Info catches up one pod at a time, so many small pods new to a graph load key by key even where together they are over the graph query engine's bulk threshold. Five new pods of 4 claims each write 20 nodes one key at a time, where one catch-up over all the pods loads them in one bulk load.
- Two members who make a claim under the same id each keep their own; a reference by the id alone, such as a citation, then names two claims.
- A step carrying the greatest Lamport value, which only a modified app writes, leaves no greater one anywhere in the note: every later step takes that value and is ordered by batch id, which starts with its writer's hash, rather than by which came after. For some pairs of writers, text typed inside another's new text then lands in the wrong place until it is saved once more, and a style another writer set cannot be taken off until the text is typed again. Notes being a prototype, this stays.
- A writer's clock, which a modified app sets as it likes, orders chat's messages and names a subject. A message dated 2100 stays the newest until then, and 50 such messages fill a window of 50. A claim dated 2100 names its subject until then, so a claim that uses the old name starts a second subject. The record store refuses an entry dated more than 10 minutes ahead, but a pod-tool does not see an entry's time.
- A host in another language reads notes only through its own implementation, held to this one by the shared vectors alone.

## Migration Plan

A note batch's id starts with its writer's 8 bytes, a rule new within version 2 of the note format. An implementation of the format that picks batch ids at random has to adopt it: until then its batches count as malformed here. Notes written before the rule do not read. Notes being a prototype, the version stays 2.

pod-agent, where Info's prototype lives, moves onto the crate: its Info becomes the crate's, and it keeps no copy of its own. Its claims, written as immutable-documents, are not read by the crate: the prototype's pods start empty again.

pod-agent's apps host the three pod-tools over the pods' own records: its computer app over the runtime, its phone app over the mobile facade, each with a graph of its own that a catch-up fills every second and its screens read alone. Its own chat, through which its agents are spoken to, stays as it is: that conversation is the assistant's, not the members'.

## Open Questions

None blocks this change.

- What becomes of chat documents of version 1 once the data access layer offers its chat archive: a new version of chat reads both, or moves the old messages into the archive. ADR-0020, DR-4, asks each version to say which versions it reads.
  - **Example:** Alice's pod holds 300 messages in one chat document. Reading both, her chat shows the 300 from the document and newer ones from the archive; moving them, it writes the 300 into the archive and reads the archive alone.
- What becomes of notes of version 2 once the platform merges mergeable-documents with Automerge: notes read both, turn the old notes into new ones, or drop them.
  - **Example:** Alice's pod holds the note "Trip" with 120 batches. Reading both, she goes on editing it in the old format; turned, it becomes a new document that holds its text; dropped, it no longer shows.
- Whose time orders what the pod-tools show. Once the data access layer hands out an entry's time, a pod-tool can take the earlier of that and the writer's, so no writer gets more than 10 minutes ahead.
