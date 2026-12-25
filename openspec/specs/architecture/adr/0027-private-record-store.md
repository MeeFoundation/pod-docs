---
status: proposed
date: 2026-12-26
---
# The private record store

> **Created by Claude, awaiting proofread.** Not reviewed by a human - do not submit or circulate as approved.

## Context and Problem Statement

Some data belongs to one member and is meant for that member's devices only. Embeddings of a pod's texts are one kind, and an assistant's chat history and memory are others. Some of it is derived from a pod's content and some comes from no pod. This ADR calls all of it [private records](../language/private-record.md).

Pod-engine syncs data in 2 ways: between a person's devices once they are linked ([ADR-0012](0012-linking-over-raw-iroh.md)), and between a pod's members, as the pod's records ([ADR-0015](0015-pod-join-over-raw-iroh.md), [ADR-0016](0016-pdn-store-is-the-platforms-own.md)). A pod's records reach every member of the pod, so they can't hold data meant for one.

Where are private records kept, and what does that store give the code that uses them?

This ADR assumes an unmodified app. It says what a user can reach through the app, and not what bytes are left on a device that has already received them. How it is done goes in a spec.

## Decision Drivers

* A member's private records reach all of their devices and no one else.
* Costly work, such as making embeddings, is done once per member.
* What was derived from a pod can be traced to it and asked about by pod.
* A member can't reach, through what was derived, content they can no longer reach in the pod.
* A device never uses derived data that no longer matches its source.

## Considered Options

* A private record store that is not divided into pods, where each record derived from a pod names that pod.
* Records of the pods the data came from.
* Nothing syncs, and each device derives its own.

## Decision Outcome

Chosen option: "A private record store that is not divided into pods", because it follows the member across devices, shows nothing to anyone else and carries no rules of membership.

* **A private record belongs to one member.** It syncs among that member's devices and never to another member.
* **The store is not divided into pods.** It is reached through the data access layer ([ADR-0022](0022-pod-tools-reach-the-record-store-through-a-data-access-layer.md)).
* **A record derived from a pod names that pod.** One question can so span pods, and a question about one pod is answered by filtering on its name.
* **Each derived item, such as an embedding, is made once per member.** One of the member's devices makes it, and the others use it without making it again.
* **A derived item records its source and its maker:** the pod, the data record and that record's version, and the model and version that made the item. An embedding made from an older version of a record is made again. Vectors of different models are never searched together.
* **Derived data is removed with its source.** A member who leaves a pod, or is removed from it, can no longer reach its content in the app, and what was derived from it is removed from their devices. When a data record is deleted, what was derived from it is removed too.
* **Another member's removal takes nothing from the rest.** The others still read what the removed member made in the pod, such as claims and chat messages, and keep what they derived from it.
* **It doesn't need the Assistant.** Search by meaning in a pod works with the Assistant disabled or its subscription inactive, and the Assistant uses the same embeddings.
* **A hidden pod of one member is an acceptable fallback** for the store, provided it has none of a pod's meaning: no one else can join it.

**Example:** Bob owns pod "Ginger", and Alice is a member. Alice makes claims about Ginger, and each of them embeds those claims. Alice's new phone receives her embeddings from her laptop and searches the claims by meaning at once. Bob then removes Alice. Her app no longer shows the pod's claims and removes her embeddings of them. Bob still reads Alice's claims and still finds them by meaning.

### Consequences

* Good, because a new device is ready to search as soon as it has synced.
* Good, because other members can't tell whether a member uses search by meaning or an assistant.
* Bad, because every member who searches a pod by meaning pays for embedding its texts, so the same text is embedded once per member.

## Validation

The decision holds when a member's second device searches by meaning without embedding what the first one did, no private record reaches another member's device, after a member leaves a pod or is removed their app shows nothing derived from it apart from the Assistant chat's history, and the other members still read what that member made.

## Pros and Cons of the Options

### A private record store that is not divided into pods

* Good, because one store holds all of a member's private data, whichever pod it came from.
* Bad, because removing a pod's data means finding every record that names it.

### Records of the pods

* Good, because pods already sync, and data would leave with its pod.
* Bad, because every member of a pod reads everything in it, and would learn who uses search by meaning.

### Nothing syncs

* Good, because no private data travels between devices.
* Bad, because a new phone would spend hours on embeddings that the member's other device already has, and the Assistant chat would stay on one device.

## Open Questions

* **Which device embeds.** With several of a member's devices online, one of them should make a given embedding ([ADR-0025](0025-ai-assistant.md), DR-3).
* **How vectors fit on a device.** Dropping some as from a cache, and compressing them, are candidates to test. Which of them works, if either, is open.
* **Access by pod for pod-tools.** A pod-tool that reaches private records has to be held to the pods it was granted. That is not decided here.
