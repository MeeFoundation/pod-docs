# Pod-tool

> Proofread by Max as of 2026-12-21. Changes made by Claude on 2026-12-22 await proofread.

## Overview

A pod-tool is an application unit that keeps one kind of a [pod](pod.md)'s content. Each pod-tool writes its content as [data records](data-record.md) into the pod's record store, and has a materialization that turns them into [graph data](graph-data.md) conforming to the ontology, through the graph query engine's interface. A pod-tool has a version, and the records it writes carry it.

A pod-tool's kind names it, and names its zone in every pod's partition of the graph: the part of the graph the pod-tool writes, from its records, when it chooses. Readers reach a pod-tool's data through its zone and the types it declares for it, never through its records or its internal state.
