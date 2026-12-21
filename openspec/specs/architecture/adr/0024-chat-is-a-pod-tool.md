---
status: proposed
date: 2026-12-16
---
# Chat is a pod-tool

> Created by Claude; not proofread yet.

## Context and Problem Statement

A pod's members talk to each other in it: Alice tells Bob that Ginger had her pill, and Bob answers. The other content of a pod, a note or a claim, is kept by a [pod-tool](../language/pod-tool.md): the pod-tool writes records into the pod's record store, reflects them into the graph through the graph query engine's interface ([ADR-0019](0019-pods-read-through-a-graph-query-engine.md)), and every host reads it from there ([ADR-0023](0023-pod-tools-every-host-shares-are-part-of-the-platform.md)).

A conversation looks different from a note. People expect a message to show on the other side within moments of being sent, while a pod's records arrive by the record store's sync, and the graph is written by a catch-up that runs after they arrive. One answer is to give chat a path of its own, past the pod-tool interface and past the graph.

Is the members' chat a pod-tool like the others, kept in the record store and read from the graph, or a component with a path of its own?

## Decision Drivers

* Every host reads a pod's conversation the same way, as it reads a pod's notes and claims.
* A message cannot be written under another member's name, and two members writing at once lose nothing.
* A screen shows a window of a long conversation, a few dozen messages at a time, without reading all of it.
* The record store and the pods service stay as they are: they give a record no meaning.
* The conversation with an assistant is a separate matter, and stays out of this decision.

## Considered Options

* Chat is a pod-tool: its messages are operations of mergeable-documents in the pod's record store, reflected into the graph, and read from there.
* Chat is a pod-tool whose messages are one record each, of the claim kind or the immutable-document kind.
* Chat is a component apart from the pod-tools: its own delivery, and screens that read its own state rather than the graph.

## Decision Outcome

Chosen option: "Chat is a pod-tool on mergeable-documents", because it keeps chat on the path every other pod-tool takes, on a data protocol the platform already has, and leaves how messages travel faster open without deciding it now.

* **A message is an operation of a chat document.** A chat document is a mergeable-document whose placer's first operation is the chat's header. A message is one more operation: its own random id, its text, the writer's clock and, optionally, the message it answers. The record store gives every operation its writer, so a message's author is whoever wrote it.
* **The pod's chat is every chat document the pod holds.** Two members who start the chat before seeing each other's each place a document, and readers read both as one conversation. Nothing is lost and nothing has to be merged away.
* **Chat reflects itself into the graph.** Its catch-up writes each chat document's messages into chat's zone of the pod's partition, as the other pod-tools write theirs. The type a message is written as belongs to the host's ontology.
* **Screens read chat from the graph.** A screen asks for a window: the newest messages, or the ones before a given offset, oldest first. It reads no record.
* **How fast a message shows is the host's to tune.** A host catches up after records arrive, on a timer while a screen is open, or both. A faster delivery of messages, below the record store, is an open question, not part of this decision.

**Example:** Bob, on his phone, writes "Ginger had her pill" in pod "Ginger". His app appends the message to the pod's chat document and catches up, so Bob sees it at once from his own graph. On Alice's computer, the operation arrives by the record store's sync, her app's catch-up writes it into her graph about a second later, and her chat window, read from that graph, shows it with Bob as its author.

### Consequences

* Good, because chat needs nothing new from the record store, the pods service or the graph query engine.
* Good, because every host reads the conversation from the graph, and a model or a search reads it there too.
* Good, because a member cannot write a message under another member's name: the author is the operation's writer.
* Bad, because a message shows on the other side only after the record store's sync and a catch-up: seconds at best, not the moment it is typed.
* Bad, because every catch-up reads every operation of every mergeable-document in the pod, and a long conversation makes that slower.
* Neutral, because the window a screen reads is ordered by the writers' clocks, so a device whose clock is wrong puts its messages in the wrong place.

## Validation

The decision holds when two members on two devices, one a phone and one a computer, each read the other's messages from their own graph after sync and catch-up, under the right author, and when two chat documents started at once read as one conversation on both.

## Pros and Cons of the Options

### Chat is a pod-tool on mergeable-documents

* Good, because a conversation is one record that grows, as a note is, and any member appends to it.
* Good, because it uses a kind of record the platform already syncs.
* Bad, because a reader reads the whole document to catch up.

### Chat is a pod-tool with one record per message

* Good, because a message is a record of its own, read and synced on its own.
* Bad, because a claim is placed once and means a statement about a subject, not a line of talk, and an immutable-document is meant for files.
* Bad, because a long conversation becomes thousands of records, and every listing of the pod lists them all.

### Chat is a component apart from the pod-tools

* Good, because it can show a message the moment it arrives, without waiting for a catch-up.
* Bad, because hosts read the conversation another way than every other content of a pod, and a model or a search reaches it through a second interface.
* Bad, because it decides now on a delivery protocol that is not yet designed.

## Open Questions

These are about how messages travel, which this decision leaves open. None of them changes what a chat document holds or how a screen reads it.

* **A real-time delivery protocol.** Messages could reach the other members' devices over a protocol of their own, faster than the record store's sync, with the record store keeping the history for new devices and for catching up. Who designs it, and where it sits among the platform's layers, is not decided here.
* **What triggers a catch-up.** A host can catch up on a timer while a chat is on screen, or on an event the record store raises when records arrive, followed by an incremental catch-up and a refresh of the screen. Which the platform offers is open.
* **Notifications.** Push services are centralised and tell their provider who talks to whom. A device can instead sync in the background, when its system lets it, and raise a notification of its own. Whether that is enough is open.
* **History in batches.** A conversation that grows for years makes each catch-up slower. Whether old messages move into batches, and how a new device reads them, is open.
