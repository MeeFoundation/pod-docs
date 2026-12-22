---
status: proposed
date: 2026-11-20
---
# AI Assistant member-private Pod data

> **Created by Claude, awaiting proofread.** Outline only: headings and placeholders, to be written later. Not reviewed by a human - do not submit or circulate as approved.

## Context and Problem Statement

_To be written: how member-private Pod data differs from the sync pod-engine already has, and why the assistant needs it. Member-private data is data about a Pod that only one member's own devices hold, such as the embeddings of the Pod's texts that member's devices made._

_Pod-engine already syncs data in 2 ways, both outside the assistant's scope and taken here as they are:_

* _**Between a person's devices**, once linked ([ADR-0012](0012-linking-over-raw-iroh.md))._
* _**Between a Pod's members**, the Pod's records ([ADR-0015](0015-pod-join-over-raw-iroh.md), [ADR-0016](0016-pdn-store-is-the-platforms-own.md))._

_Neither carries data that belongs to a Pod but is meant for one member's devices only. To be written: why the assistant needs that, and what it asks of pod-engine without saying how pod-engine provides it._

_This ADR says what is needed. How it is done goes in a spec under [components/ai-assistant](../../components/ai-assistant)._

## Decision Drivers

* _To be written._

## Considered Options

* _To be written._

## Decision Outcome

Chosen option: _to be written._

### Consequences

* _To be written._

## Validation

_To be written._

## Pros and Cons of the Options

_To be written._

## More Information

_To be written._ Prior work to draw on, in pdn-agent: _ADR-0027 (saying what is not yet embedded), ADR-0029 (member-private Pod data syncs to the member's own devices only), and its companion-Pod workaround._
