# Proposal: pod-tools

> Created by Claude; not proofread yet.

## Why

A pod's records mean nothing to the platform: the record store keeps payloads as opaque bytes, and the pods service hands a mergeable-document's operations back unmerged ([pdn-node pods](../../specs/components/mee-pdn/pdn-node/pods/spec.md)). Every application has so far carried its own pod-tools to give them meaning, so two applications showing one pod can read its content differently. [ADR-0023](../../specs/architecture/adr/0023-pod-tools-every-host-shares-are-part-of-the-platform.md) makes the pod-tools that hosts share a component of the platform. This change specifies and builds the first of them: the reading of mergeable-documents by their format, notes, Info's claims and the members' chat ([ADR-0024](../../specs/architecture/adr/0024-chat-is-a-pod-tool.md)), each reflected into the graph, where hosts read it.

**Example:** Alice and Bob edit the note "Trip" in one pod at once, in two applications. Today each application decodes and merges the operations with its own code, and the note reads the same on both only while the two implementations agree byte for byte. With this change both link `crates/pod-tools`, and the same operations fold into the same text on both.

## What Changes

- A new crate in mee-pdn, `crates/pod-tools`, which depends on `pdn-types` and the graph query engine alone and reaches a pod's record store through an interface its host implements.
- Mergeable-documents of a format: a document is of a format by its placer's header, and what does not decode is counted as malformed.
- Notes: the note format, version 2, its fold into one text, a causal tree of characters ordered by Lamport clocks, and the turning of an editor's changes into batches. An implementation of the same format in another language exists, and the shared test vectors hold the two to the same bytes and the same folds.
- Notes reflected into the graph: each note, folded, as one node of a type the host names, so a host reads notes from the graph alone.
- Info: claims placed as records of the platform's claim kind, checked against their type's shape, reflected with their subjects into the graph, found by type, field and subject, and made from forms.
- Chat: a pod's conversation as messages appended to chat documents, mergeable-documents of the chat format, version 1; every chat document the pod holds read as one conversation; messages reflected into the graph and read from there a window at a time.
- ADR-0023, ADR-0024 and four capabilities under `components/mee-pdn/pod-tools`.

## Out of Scope

- The board's format, which is a mergeable-document too and follows as a change of its own.
- How chat messages could travel faster than the record store's sync, what triggers a catch-up, notifications, and batching a long chat's history: ADR-0024's open questions.
- The conversation with an assistant, which is not the members' chat.
- Deleting a claim or a note, which waits on record deletion (the open change `pods-record-deletion`).
- Bounding a note's history: a note keeps every operation for as long as the pod lives.
- What a person or a model sees: screens, when a batch goes out, retries, tool descriptions and permissions stay with each host.
- A host binding in mee-pdn: the mobile host does not offer the pod-tools; pdn-agent's phone app links them through a library of its own.

## Capabilities

### New Capabilities

- `components/mee-pdn/pod-tools/mergeable-documents`: how a pod-tool finds its documents among every mergeable-document of a pod, and how it reaches the record store.
- `components/mee-pdn/pod-tools/notes`: the note format, its fold, the editing that writes it, and its reflection into the graph.
- `components/mee-pdn/pod-tools/info`: Info's claim record, its checks, its reflection into the graph, its subjects and its forms.
- `components/mee-pdn/pod-tools/chat`: the chat format, the pod's chat as every chat document it holds, a message's author, and its reflection into the graph and the windows read from there.

### Modified Capabilities

None.

## Impact

- **mee-pdn**: `crates/pod-tools`, its line in the workspace's members and in `CLAUDE.md`. No other crate changes.
- **pod-docs**: ADR-0023, ADR-0024, this change and its four capabilities.
- **The open change `pods-mergeable-document-merge`**: for notes, this change takes a merge of the platform's own, run on every reader, with each operation naming what it depends on. That change's questions stay open for other content.
