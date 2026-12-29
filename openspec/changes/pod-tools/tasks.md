# Tasks: pod-tools

> Created by Claude; not proofread yet.

Every scenario in this change's deltas is a test of `crates/pod-tools`, on a pod of a real runtime where it reads records, and a test must fail with its mechanism removed.

## 1. Specification

- [x] 1.1 ADR-0023: pod-tools that apps share ship in pod-engine
- [x] 1.2 Deltas: mergeable-documents, notes, info
- [ ] 1.3 ADR-0023, the three specs, the proposal and the design proofread by Max
- [x] 1.4 ADR-0024, chat, a starter record of ideas and requirements from past conversations, moved to the assistant work ([pod-docs#112](https://github.com/MeeFoundation/pod-docs/pull/112))
- [x] 1.5 Deltas: chat; notes reflected into the graph
- [ ] 1.6 The chat delta and the notes reflection proofread by Max

## 2. The crate implements this design

- [x] 2.1 The crate reaches the record store through `Records`, which the host implements, and depends on `pdn-types` and the graph query engine alone (D1)
- [x] 2.2 A document is of a format by its placer's header; a header by another member, a second header and an operation off the format are counted as malformed (D2)
- [x] 2.3 The note format, version 2, read and written byte for byte; the shared vectors decode, encode back and refuse the malformed ones (D3)
- [x] 2.4 The fold: the shared folds in either order, concurrent styles both holding, the later step on one attribute winning, a run waiting for its parent (D3, D4)
- [x] 2.5 An editor's changes become steps: keys in a row extend one step, a restyle writes only what changed, a batch is due from 1,000 steps or 256 KiB, and one over 1,048,576 bytes is not written
- [x] 2.6 Info's claim record on the claim kind, marked `info/1`; a claim of another format left alone (D5)
- [x] 2.7 A claim checked before it is placed: its type carried, its value fitting the shape, its id not taken (D5)
- [x] 2.8 Info reflects its claims and their subjects, one member's first record of a claim id standing and a subject as its newest claim names it; a made claim reads at once (D6)
- [x] 2.9 Subjects found by id or name, forms derived from shapes and read back with blanks dropped
- [x] 2.10 The crate's CLAUDE.md and its line in pod-engine's CLAUDE.md describe this design
- [x] 2.11 Notes reflect every note, folded, into the graph, of the host's type; a whole new text becomes one replace (D7)
- [x] 2.12 The chat format, version 1; a blank message refused; an operation off the format and a second header shown as nothing (D8)
- [x] 2.13 Every chat document the pod holds read as one chat; a message's author is its writer; a window read from the graph, newest messages oldest first (D8)

## 3. The crate in pod-engine

- [x] 3.1 `crates/pod-tools` in pod-engine, named in the workspace's members, with its tests and its line in `CLAUDE.md`
- [x] 3.2 The crate passes pod-engine's lints and checks: `just check` clean, and every crate it uses already in the workspace's lock
- [x] 3.3 pod-agent's Info runs on the crate, its own copy deleted, and its tests pass
- [x] 3.4 pod-agent hosts the three pod-tools over the pods' own records, natively on a computer and through the facade on a phone, its screens reading the graph alone
- [x] 3.5 Bob on the phone and Alice on the computer read each other's messages, notes and claims from their own graphs

## 4. Gates

- [x] 4.1 `openspec validate --all --strict` and `python3 -I scripts/check-docs.py` pass
- [ ] 4.2 pod-engine's CI passes on the pull request

## 5. The reviews of 2026-12-18 and 2026-12-22

- [x] 5.1 Pod-tools register a version and are materialized by the engine (D9)
- [x] 5.2 A newer version's records are counted; the graph holds a bounded text
- [x] 5.3 A stand-in data access layer between the pod-tools and `Records` (D1)
- [x] 5.4 pod-agent adapted: its tests and a short load test pass

## 6. Follow-ups

- [x] 6.1 A catch-up reads its keys before the records and removes the keys no record stands for; a restart and a takeover leave the same keys
- [x] 6.2 A note's revision is a digest of what is read of it; spans are merged before the fold takes them apart; claim ids are 64 random bits
- [ ] 6.3 A catch-up reads only what was added since the last one: the record store, or the data access layer, hands out a document's operations after a given one, and the event names the record that changed

## 7. Decisions on the review of pod-docs#106 (2026-12-25)

- [x] 7.1 A whole-text save names the text it started from, and writes nothing over a changed or overlong note (D10)
- [x] 7.2 A claim and a message are keyed by their writer; a note's batch id names its writer (D3, D6, D8)
- [x] 7.3 Info's registered version names the host's types (D6)
- [x] 7.4 pod-agent adapted: its screens warn when a note changed while it was edited

## 8. The review of 2026-12-29

- [x] 8.1 Notes are marked a throwaway prototype; the shared vectors hold the rule on a batch's writer (D3)
- [x] 8.2 A text over the bound is not saved, and a longer note is saved from all of it (D10)
- [x] 8.3 A write that is written and not shown says so (D9)
- [x] 8.4 Of one writer's messages under one id the first stands (D8)
- [x] 8.5 A newer header counts every operation of its document (D9)
- [x] 8.6 pod-agent adapted: its tests pass
