# Tasks

> **Created by Claude, awaiting proofread.** Not reviewed by a human - do not submit or circulate as approved.

## 1. Specs

- [x] 1.1 Delta specs for the materialization interface, queries and storage
- [ ] 1.2 Proofread by Max
- [x] 1.3 Delta spec for the vector index, and ADR-0029

## 2. Engine

- [x] 2.1 A registration carries a version, and another version is refused
- [x] 2.2 `Client` held to its grant
- [x] 2.3 Materializers and `deliver`
- [x] 2.4 A partly written key keeps no revision
- [x] 2.5 Each scenario of the delta specs is a test
- [x] 2.6 One materialization at a time for each client and partition, and clearing a client takes the kinds under it
- [x] 2.7 Waiting calls share one run, a materialization delivers no event, and a write is checked against the grant and the registration under the write lock
- [x] 2.8 A search by meaning goes through a handle and keeps to the partitions it reads
- [x] 2.9 A client can be limited to one partition, a materialization gets it so, and the pod-tools limit theirs to their pod
- [x] 2.10 Removing a partition takes its entries out of every vector index too

## 3. Clients

- [x] 3.1 pod-tools declare versions and types, are materialized by the engine, and count newer records
- [x] 3.2 pod-agent registers versions and takes over on a change
- [x] 3.3 pod-engine's checks and pod-agent's tests pass

## 4. Archive

- [ ] 4.1 Update the main spec tree's prose, which deltas don't reach: the Purpose of `materialization-interface` (the engine calls registered materializations on events, and still reads no record), the Purpose of `queries` (a client's handle follows its grant), the vocabulary's `handle`, `registration` and `kind` rows (grants, versions, kinds under a kind) and new rows for `grant`, `event` and `materialization`, and the sentence of ADR-0020 that says what the engine's spec does today (that it replaces a kind's ontology)
