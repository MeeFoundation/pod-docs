# Mergeable-documents

> Created by Claude; not proofread yet.

## Purpose

How a pod-tool reads the mergeable-documents of its own format among every mergeable-document a pod holds ([ADR-0023](../../../../architecture/adr/0023-pod-tools-that-apps-share-ship-in-pod-engine.md)). The record store labels a record by its kind alone, and any member may append an operation to any mergeable-document ([pdn-node pods](../../pdn-node/pods/spec.md)). So a pod-tool recognises its documents by what their operations say, and counts what it cannot read rather than guessing at it. A pod-tool reaches the record store through an interface its host provides: one identity's access to one pod, writing every record under that identity's own name. No pod-tool here adds an access rule of its own: the pods service refuses an identity that is no member of the pod, as the pods scenarios "A co-located non-member identity does not reach the pod", "A non-member edits nothing" and "A non-member opens no reader" prove.

## ADDED Requirements

### Requirement: A document is of a format by its placer's header

A mergeable-document SHALL be of a format when an operation written by the member the record is placed under decodes as that format's header. The first such operation, in the order the record store lists them, SHALL be the document's header. Every other operation that decodes as one of the format's operations SHALL be the document's, with its writer, in the order the record store lists them. An operation off the format, a header written by any other member, and a header after the first SHALL be counted as malformed and SHALL count for nothing else.

**Example:** in pod "Ginger", Alice places the mergeable-document "milk, eggs", whose first operation is no note header, and the note "Groceries", whose first operation is a note header; she appends "not a note operation" to the note. Bob then appends a note header to each document.

| document | read as a note |
|---|---|
| "milk, eggs" | none: its placer wrote no note header, and Bob's header is not the placer's |
| "Groceries" | the note "Groceries", with 2 operations counted as malformed: Alice's operation off the format and Bob's header |

#### Scenario: A member's header does not make another member's document a note

- **WHEN** Alice places a mergeable-document of another format and a note, appends an operation off the note format to the note, and Bob appends a note header to each
- **THEN** Alice's notes are "Groceries" alone, with 2 operations counted as malformed

### Requirement: A pod-tool reaches a pod's record store through its host

A pod-tool SHALL read and write a pod's records only through a data access layer of the crate, which passes each call to the interface its host provides for one identity in one pod: name that identity, place a record of a kind, append an operation to a mergeable-document, read a record's payload, read a mergeable-document's operations each with its writer, and list the pod's records. Every record and operation SHALL be written under that identity's own name. A pod-tool SHALL depend on no host. It SHALL add no access rule of its own: who may read or write a pod's records is the record store's to decide ([pdn-node pods](../../pdn-node/pods/spec.md)), where each permission is stated with the denial beside it.

**Example:** on Alice's phone, the host gives the notes pod-tool Alice's access to pod "Ginger", over the runtime's pods service. Every operation the notes pod-tool writes is under Alice's name, and every operation it reads comes with its writer, Alice or Bob.

#### Scenario: Two members edit one document through their hosts

- **WHEN** Alice places a note in a pod through her access, and Bob, a member of the pod on the same node, appends an operation to it through his
- **THEN** both read the note with both operations, each under the name of the member that wrote it

### Requirement: The engine materializes a pod-tool on the events of a pod

A pod-tool SHALL register its version and its materialization with the graph query engine, and SHALL write the graph only through the client it is granted. Its work in a pod SHALL go through that client limited to the pod's partition. A write of its own SHALL place or append the record, announce the pod-tool's event, and read back from the graph. A failure after the record is written does not mean that it was not written: the pod-tool SHALL answer such a failure with an error that says the record is written, so the host does not write it again. Records that arrived SHALL reach the graph when the host delivers `records-changed` for their pod, with no other call.

A pod-tool's catch-up is what its materialization runs: it brings the pod-tool's zone of one pod in line with the pod's records, writing what is new or changed and removing every key no record stands for. It SHALL read the keys its zone holds before it reads the records, so a key written between the two is kept. The graph may be behind the records, or made again, when a host starts, so a host SHALL deliver `records-changed` for every pod it grants once it has registered its pod-tools.

**Example:** Bob's message arrives on Alice's phone. Her host delivers `records-changed` for the pod, the engine calls chat's materialization, and her chat window shows the message.

#### Scenario: A message written and not shown says so

- **WHEN** Alice sends a message, its record is written, and the graph then shows nothing of it
- **THEN** the send answers that the message, named by its id, is written and not shown, and after a catch-up her window holds it once

#### Scenario: An event materializes what arrived

- **WHEN** a message is appended to a pod's chat document, and the host delivers `records-changed` for the pod
- **THEN** the chat window holds it, with no catch-up called

#### Scenario: A restart and a takeover leave the same keys

- **WHEN** a pod holds a note, two messages and a claim, the graph is opened again, and then each pod-tool is cleared and registered anew
- **THEN** after each of the two, one `records-changed` for the pod leaves every zone holding the keys it held before

### Requirement: A newer version's records are counted, not dropped

A record or operation of a newer version of a format SHALL be counted for its pod, apart from the malformed, so the host can tell the member there is content it does not show. The records beside it SHALL be read. A new kind of operation SHALL be written under a new format version, so an older reader counts it rather than taking it for malformed. Every operation, the header included, SHALL be written under the oldest version of its format that can express it, so an older reader goes on reading all it can. Where the placer's header is of a newer version, every operation of the document SHALL be counted, since the reader shows none of them.

**Example:** Bob's app is newer and writes a message in chat format 2. Alice's chat shows the other messages and counts 1 newer one.

#### Scenario: A newer header counts every operation of its document

- **WHEN** a note's header is of note format 3, one batch follows it, and notes materialize the pod
- **THEN** no note is shown, and 2 newer operations are counted for the pod

#### Scenario: A newer operation is counted and the rest are read

- **WHEN** a chat document holds a message of version 1 and one of version 2, and it is materialized
- **THEN** the window holds the first, and 1 newer operation is counted for the pod
