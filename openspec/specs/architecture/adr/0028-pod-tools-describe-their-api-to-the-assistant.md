---
status: proposed
date: 2026-12-24
---
# Pod-tools describe their API to the Assistant

> **Created by Claude, awaiting proofread.** Not reviewed by a human - do not submit or circulate as approved.

## Context and Problem Statement

The Assistant changes pod data only through pod-tools ([ADR-0025](0025-ai-assistant.md), DR-5). Its language model chooses which operation to call, so it needs a description of the operations that a model can read. A [pod-tool](../language/pod-tool.md) today has an interface for code and none for a model.

How does the Assistant learn what each pod-tool can do?

**Example:** Alice writes "add to Ginger's note: flea treatment on the 3rd". The Assistant has to learn that the notes pod-tool can change a note's text, what that takes, and that the other members of pod "Ginger" will see the change.

## Decision Drivers

* The Assistant changes pod data only through pod-tools.
* A new pod-tool becomes usable by the Assistant without a change to the Assistant.
* The user confirms changes, so the Assistant has to know what an operation changes and who will see it.
* What the Assistant is told about a pod-tool matches the version of the pod-tool on the device.

## Considered Options

* Each pod-tool publishes a description of its API.
* The Assistant keeps its own list of operations for each pod-tool.

## Decision Outcome

Chosen option: "Each pod-tool publishes a description of its API", because the pod-tool is the one place that knows what its operations do, and the description then changes together with them.

* **Every pod-tool that the Assistant can use publishes a description of its operations,** in a form a language model can use, probably in the style of the Model Context Protocol (MCP).
* **The description ships with the pod-tool** and matches its version.
* **It says what an operation does and what it needs,** whether it reads or changes data and, for a change, whether other members will see it and whether it replaces something.
* **An operation that changes data carries the mark** that the change was made on the user's behalf ([ADR-0025](0025-ai-assistant.md), DR-2).

The Assistant reads pod data through the graph query engine ([ADR-0025](0025-ai-assistant.md), DR-4). The description is how it changes that data.

**Example:** the notes pod-tool describes an operation that sets the text of a note: it takes the note and the new text, changes data, is seen by every member of the pod, and replaces the text. From that the Assistant knows to ask Alice to confirm before it calls it.

### Consequences

* Good, because adding a pod-tool to an app gives the Assistant its operations.
* Good, because the Assistant can apply the same confirmation rule to every pod-tool.
* Bad, because every pod-tool has one more interface to write, version and test.
* Bad, because a description that is wrong about what an operation changes leads the Assistant to skip a confirmation it owes.

## Validation

The decision holds when the Assistant changes a new pod-tool's data with no change to the Assistant's code, and each pod-tool has a test that its operations change what its description says and nothing else.

## Pros and Cons of the Options

### Each pod-tool publishes a description of its API

* Good, because the description and the behaviour have one owner.
* Bad, because the pod-tool has to know it may be used by a model.

### The Assistant keeps its own list of operations

* Good, because pod-tools stay as they are. The prototype Assistant works this way.
* Bad, because every new or changed pod-tool means a change to the Assistant, and the two can drift apart unnoticed.

## More Information

### Open questions

* **The format.** Whether it is MCP itself or a format like it is open.
* **A description is text the model reads.** It can steer the model, although only the user's messages are meant to be instructions ([ADR-0025](0025-ai-assistant.md), DR-6). Every pod-tool is our own code today. What checks a description from anyone else is open.
* **The mark.** Where an operation records that the Assistant made a change, and who can see it, is open with [ADR-0025](0025-ai-assistant.md), DR-2.
