---
status: proposed
date: 2026-12-29
---
# Pod-tools that apps share ship in pod-engine

> proofread by Max

## Context

Alice and Bob may read the same pod through different apps. If each app carried its own [pod-tools](../language/pod-tool.md), each would decode and merge the pod's records with its own code.

## Decision

A pod-tool that more than one app uses is part of [pod-engine](../language/pod-engine.md), which every app links.

* It owns what its records hold and how that merges on every reader; how they are stored is the data access layer's ([ADR-0022](0022-pod-tools-reach-the-record-store-through-a-data-access-layer.md)). The record store and the pods service learn no format.
* Screens, model tools and permissions stay the app's.
* A pod-tool that only one app uses can stay in that app.

## Consequences

* Apps on the same version of pod-engine read a pod with the same code. How different versions share a pod is [ADR-0020](0020-pod-tools-write-replace-and-remove-their-own-graph-data.md), DR-4.
* An app that can't link pod-engine has to implement the pod-tool again.
