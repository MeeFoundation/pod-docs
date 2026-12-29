# Data record

> Proofread by Max. Changes made by Claude on 2026-12-29 await proofread.

## Overview

One item that a [pod-tool](pod-tool.md) writes into a [pod](pod.md)'s record store, signed by one device: a record as [ADR-0017](../adr/0017-keri-identity-layer.md) uses the word. A claim and an immutable-document are one data record each. A mergeable-document, such as a note, is many: one for each operation. Data records are the authoritative source of the pod's data and sync to every member of the pod.

**Example:** Alice places a note in the pod "Ginger" and Bob edits it twice. The note is one mergeable-document and several data records, and each of Bob's edits adds one.
