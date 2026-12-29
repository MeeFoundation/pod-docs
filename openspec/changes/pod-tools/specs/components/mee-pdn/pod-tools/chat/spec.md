# Chat

> Created by Claude; not proofread yet.

## Purpose

What a pod's chat is and how readers reach it ([ADR-0023](../../../../architecture/adr/0023-pod-tools-that-apps-share-ship-in-pod-engine.md)). The chat is the conversation of a pod's members: every message of every chat document the pod holds, a chat document being a [mergeable-document](../mergeable-documents/spec.md) whose placer wrote the chat's header and whose other operations are messages. Chat reflects its messages into its zone of the graph through the graph query engine's interface ([ADR-0019](../../../../architecture/adr/0019-pods-read-through-a-graph-query-engine.md)), and readers read them from there, a window at a time. The type a message is written as is the host's. How messages could travel faster than the record store's sync is outside this capability.

This capability is a throwaway prototype, not the full chat. A chat's data is the pod's rather than any one member's, and the data access layer ([ADR-0022](../../../../architecture/adr/0022-pod-tools-reach-the-record-store-through-a-data-access-layer.md)) is to give it a type of its own. Until then a chat document sits in the record store under the name of the member who placed it. Which member may change or delete what in a chat is not defined yet.

A name in a message is plain text. Name suggestions, and mentions that keep a subject ([ADR-0021](../../../../architecture/adr/0021-subject-creation-ux.md)), are left for later.

## ADDED Requirements

### Requirement: A chat's operations have one layout

A chat's operations SHALL have the layout below, version 1, integers big-endian. An operation off the layout in any byte SHALL be malformed, and a writer SHALL write no operation a reader would refuse.

Every operation starts with:

| offset | size | field |
|---|---|---|
| 0 | 4 | magic `CHAT` |
| 4 | 1 | version, 1 |
| 5 | 1 | kind: 0 header, 1 message |

A header goes on with the time it was placed, a u64 of milliseconds since 1970 by the placer's clock, and nothing after it. A message goes on with:

| size | field |
|---|---|
| 16 | message id, random |
| 8 | time: milliseconds since 1970 by the writer's clock |
| 1 | 0, or 1 when the message answers another |
| 16 | the id of the message it answers, present only after a 1 |
| … | the text: the rest of the operation, UTF-8, not blank |

A message whose text is blank SHALL NOT be written.

**Example:** Alice's message "Ginger had her pill", answering nothing, is 50 bytes: 6 of prefix, 16 of id, 8 of time, the byte 0, and 19 of text.

#### Scenario: A blank message is not sent

- **WHEN** Alice sends a message whose text is spaces and a line break
- **THEN** it is refused as blank, and nothing is appended

#### Scenario: An operation off the format is shown as nothing

- **WHEN** a chat document holds 5 messages, and Alice appends an operation off the format and a second chat header to it
- **THEN** the chat still holds 5 messages after a catch-up

### Requirement: The pod's chat is every chat document it holds

A pod's chat SHALL be every message of every chat document the pod holds, read as one conversation in the order of the writers' clocks. A member who sends a message SHALL append it to the chat document whose header is the oldest by the placer's clock, the record breaking a tie, and SHALL place a chat document only where the pod holds none. A message one member appends twice under one id SHALL be read once.

**Example:** Bob, offline, starts the chat at 10:00:01 and writes "from Bob"; Alice, offline too, starts it at 10:00:02 and writes "from Alice". Once both documents reach both devices, both read "from Bob" and then "from Alice".

#### Scenario: Two chats started at once read as one

- **WHEN** Alice and Bob each place a chat document with one message, Bob's written earlier by his clock
- **THEN** each of them, after a catch-up, reads Bob's message and then Alice's, in one window

### Requirement: A message's author is its writer

A message's author SHALL be the member the record store names as the writer of its operation. A message SHALL carry no author of its own.

**Example:** Bob answers Alice's message in the chat document Alice placed. His message reads as Bob's, though the document is Alice's.

#### Scenario: A member's message in another member's document is their own

- **WHEN** Bob answers Alice's message, appending to the chat document Alice placed
- **THEN** Alice reads his answer with Bob as its author, in reply to her message

### Requirement: Every message is reflected into the graph and read from there

Chat SHALL write the messages of every chat document the pod holds into chat's zone of the pod's partition of the graph, each message as a key of its own, under its document's key, its writer and its id, so one member's message never stands in place of another's, holding one node named by its id, of the type the host names, with its text, the message it answers, its author and its time. A key's revision SHALL be a digest of the message it holds, and a catch-up SHALL write only the keys whose revision it has not written. Of one writer's messages under one id in one chat document, the first in the order the record store lists them SHALL stand, whichever reached a device first. A key that no chat document the pod holds stands for SHALL be removed, and a catch-up SHALL keep a message sent while it reads the records. A reader SHALL read the chat from the graph alone, as a window: the newest messages up to a count, or the ones before an offset from the newest, oldest first, with how many the chat holds in all. A message sent SHALL be caught up before the send returns, so its writer reads it at once.

**Example:** the chat of pod "Ginger" holds 5 messages. A window of 2 reads messages 4 and 5; a window of 2 at offset 2 reads messages 2 and 3; both say the chat holds 5.

#### Scenario: A message is read by the other member from their own graph

- **WHEN** Alice sends a message, and Bob, a member of the pod with a graph of his own, reads his chat before and after his chat catches up
- **THEN** before, his window holds no message; after, it holds Alice's message as she reads it

#### Scenario: Another member's message under the same id displaces nothing

- **WHEN** Alice sends a message, and Bob appends another text under its id to the same chat document, and Alice's chat catches up
- **THEN** her window holds both messages, and hers under its author and id reads as she sent it

#### Scenario: Of one writer's messages under one id the first stands

- **WHEN** a chat document holds "vet on Friday" and then "vet cancelled" under one id of one writer, and a device catches up before the first has arrived and again after it
- **THEN** its window reads "vet cancelled", and then "vet on Friday"

#### Scenario: A window reads the newest messages oldest first

- **WHEN** Alice sends 5 messages, and reads a window of 2, and a window of 2 at offset 2
- **THEN** the first holds messages 4 and 5, the second messages 2 and 3, and both say the chat holds 5

#### Scenario: A catch-up writes only the messages that are new

- **WHEN** Alice's chat holds 5 messages, a sixth is appended to its document, and her chat catches up twice
- **THEN** the first catch-up writes the sixth message's key alone and replaces none, the second writes nothing, and the window holds 6 messages

#### Scenario: A key no chat document stands for is removed

- **WHEN** chat's zone holds a key of a whole chat document beside the keys of its messages, and chat catches up
- **THEN** that key alone is removed, and the window holds every message as before

#### Scenario: A message sent during a catch-up stays

- **WHEN** Alice sends a second message while her chat's catch-up is reading the records
- **THEN** the catch-up removes nothing, and her window holds both messages

### Requirement: A message is bounded

A message whose text is over 65,536 bytes SHALL be refused before anything is written. A message's text in the graph SHALL be at most 65,536 bytes, whatever its records hold.

**Example:** Bob pastes a 100 KB message into chat. It is refused, and the pod holds no record of it.

#### Scenario: A message over the bound is not sent

- **WHEN** a message of 65,537 bytes is sent
- **THEN** it is refused, and the pod holds no record of it
