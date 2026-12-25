---
status: proposed
date: 2026-12-23
---
# Chat: a starter record

> proofread by Max

> **Has a throwaway prototype.** pod-engine's `crates/pod-tools` carries a prototype chat, which the `pod-tools` change specifies. It is not the chat this record describes.

**This is a starter of the chat ADR, which contains ideas and requirements from the past conversations.** It is not a full design. The date after each item is the meeting it comes from.

## Context

The members of a pod talk to each other in it. Chat was taken as an example of a more complex [pod-tool](../language/pod-tool.md), to test the design of the pod-tool interface (2026-12-18). How chat messages travel, the chat's backend, was left outside that work (2026-12-18), and chat is not in the first MVP (2026-12-18).

## Decisions

* **Chat is tried as a pod-tool,** on the same interface as the others (2026-12-16, 2026-12-18).
* **The chat with the assistant is separate** from the members' chat (2026-12-16).
* **There is one chat, provided by pod-engine.** Members get no choice between chats (2026-12-18).
* **A message is not stored as a record of its own,** because each record carries its own metadata. Messages are stored in compressed batches, with an index of what each batch holds (2026-12-18). The layer that does this is [ADR-0022](0022-pod-tools-reach-the-record-store-through-a-data-access-layer.md).
* **Deleting a message is one request.** The index marks the message deleted, and it doesn't reach the graph (2026-12-18).
* **Members may run different versions of chat in one pod,** and are not forced to update. The graph on a device holds one version (2026-12-22, [ADR-0020](0020-pod-tools-write-replace-and-remove-their-own-graph-data.md), DR-4).

## Requirements

* A chat can grow very large and last a long time (2026-11-26).
* A screen shows the current window of a chat, and new messages appear within seconds while it is open (2026-12-16).
* A search finds words in chat beside the pod's other content (2026-11-18).
* A device doesn't have to keep a chat's whole history, which may span years (2026-12-18).
* A member on an older version learns that there are newer messages they can't read (2026-12-15, 2026-12-22).

## Ideas

* **A real-time protocol for chat** in pod-engine, with the record store keeping only the history in batches, for new devices and catching up (2026-12-16).
* **Chat built on mergeable-documents,** with the rules of its format in the pod-tool (2026-12-15).
* **Reading chat straight from its own module,** not from the graph. The other view was that writing the graph incrementally, when new records arrive by sync, is fast enough (2026-12-16).
* **Local notifications** raised after a background sync, since push services tell their provider too much. They would be unreliable (2026-12-16).
* **A newer version's message shown as plain text,** with a note that it may not be shown exactly (2026-12-22).

## Open Questions

* Which real-time protocol carries messages, and where it sits in pod-engine (2026-12-16).
* Whether a chat without push notifications is acceptable (2026-12-16).
* How old messages are trimmed from a device (2026-12-18).
* Whether chat's batches are a type of the data access layer or have their own way into the record store (2026-12-18).
* When the assistant reads a pod's chat, how it answers once rather than once per device (2026-11-26).
* Whether a version of chat reads the records of every version or only its own (2026-12-22).
