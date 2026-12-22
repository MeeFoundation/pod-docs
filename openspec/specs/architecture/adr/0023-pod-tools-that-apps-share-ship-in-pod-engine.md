---
status: proposed
date: 2026-12-22
---
# Pod-tools that apps share ship in pod-engine

> **Created by Claude, awaiting proofread.** Not reviewed by a human - do not submit or circulate as approved.

## Context and Problem Statement

A pod's members keep their content in it through [pod-tools](../language/pod-tool.md): a note, a chat, structured information about the people and things the pod is about. A pod-tool writes its content as data records into the pod's record store and materializes them into the graph ([ADR-0020](0020-pod-tools-write-replace-and-remove-their-own-graph-data.md), DR-1). The record store and the pods service give a record no meaning: a payload is opaque bytes, and a mergeable-document's operations reach a reader as they were written, unmerged. The format of the bytes, the merge of concurrent edits and what goes into the graph are all the pod-tool's.

If each app carried its own notes, Alice's app and Bob's app would decode and merge the same records with different code. ADR-0020, DR-4 sets how versions of one pod-tool share a pod. With independent implementations, every app would have to keep those rules with every other.

Where does the code of a pod-tool that more than one app uses live?

## Decision Drivers

* Members of a pod read its content the same way, whichever app they use.
* A mergeable-document reads the same whatever order its operations arrived in, and keeps every member's concurrent edits.
* The record store and the pods service stay as they are: they give a record no meaning and work with no pod-tool present.
* Screens, timers, tool descriptions for a model and permissions stay the app's.

## Considered Options

* A shared pod-tool is part of pod-engine, which every app links.
* Each app implements the pod-tools it needs, against written formats and shared test vectors.
* The pods service decodes and merges records, and hands a reader a document's state.

## Decision Outcome

Chosen option: "A shared pod-tool is part of pod-engine", because apps on one version of pod-engine then decode and merge a pod's records with the same code.

* **It is above the record store.** A shared pod-tool owns its data records' format, the merge of its mergeable-documents and their materialization into the graph. The record store and the pods service learn nothing of it.
* **It is a client of the record store and the graph query engine** (ADR-0020, DR-1). It writes its data records under the member's own identity, through the data access layer ([ADR-0022](0022-pod-tools-reach-the-record-store-through-a-data-access-layer.md)), and reads the pod's data from the graph.
* **It merges on every reader.** The merge of a mergeable-document runs in the pod-tool that owns the document's format, on each device, from the operations the device holds. What the merge needs travels in the operations themselves.
* **It decides which types its data takes** (ADR-0020, DR-1). The app supplies the types the graph is opened with.
* **What people and models see is the app's.** The pod-tool offers a typed interface, and each app builds its screens, timers and model tools on it.

**Example:** Alice's app and Bob's app link the same version of pod-engine. Alice edits the note "Trip" on her phone while Bob edits it on his laptop. Both devices fold both members' operations with the same code and show "Hello brave world", with "world" in bold.

### Consequences

* Good, because apps on one version of pod-engine read a format with one implementation, and a fix reaches every app that updates.
* Good, because the record store and the pods service stay free of every format.
* Bad, because apps update at different times, so two versions of a pod-tool still read and write one pod (ADR-0020, DR-4).
* Bad, because an app that can't link pod-engine, such as one written in another language, carries an implementation of its own, held to pod-engine's only by shared test vectors.
* Bad, because every device computes a document's state itself, from all of its operations.
* Neutral, because a pod-tool only one app uses can stay in that app, and moves into pod-engine when a second app needs it.

## Validation

The decision holds when every implementation of a shared format reads that format's test vectors alike, two members' concurrent edits of one document read the same on both their devices, and the record store and the pods service build and pass their tests with no pod-tool present.

## Pros and Cons of the Options

### A shared pod-tool is part of pod-engine

* Good, because a format, its merge and its materialization are written, tested and fixed once.
* Good, because the layers that sync records stay as they are.
* Bad, because an app in another language can't link it.

### Each app implements its own pod-tools

* Good, because each app keeps its own language and release schedule.
* Bad, because every format and merge has as many implementations as there are apps, and a change has to reach all of them before any member writes with it.

### The pods service decodes and merges records

* Good, because every reader of the pods service gets a document's state with no code of its own.
* Bad, because the layer that syncs records has to learn every format, and each new pod-tool changes it.

## More Information

The open change `pods-mergeable-document-merge` asks which merge a mergeable-document takes and where it runs. For notes, the change `pod-tools` takes a merge of pod-engine's own, run in the notes pod-tool on every reader, with each operation naming what it depends on.

The data access layer isn't built yet. A stand-in in `crates/pod-tools` passes each call to the record store through an interface the app implements (change `pod-tools`).
