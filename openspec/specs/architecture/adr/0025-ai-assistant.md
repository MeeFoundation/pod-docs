---
status: proposed
date: 2026-12-24
---
# The Assistant: what it is, what it reads and changes, and whose its data is

> **Created by Claude, awaiting proofread.** Not reviewed by a human - do not submit or circulate as approved.

This ADR holds the decision records about the Assistant: an AI agent that works for one user and helps them keep and organize what is in their pods. What the user sees and can ask it is described in the product design, [elepod-app `assistant.md`](https://github.com/MeeFoundation/elepod-app/blob/main/assistant.md). How pod-tools describe their API to the Assistant is [ADR-0028](0028-pod-tools-describe-their-api-to-the-assistant.md), and member-private pod data is [ADR-0027](0027-ai-assistant-member-private-pod-data.md).

## Terms

* **app**: what a user installs. It links pod-engine.
* [**pod-engine**](../language/pod-engine.md): the library an app links. It ships the record store, the graph query engine and the pod-tools.
* **graph query engine**: the part of pod-engine that holds the graph and answers queries over it ([ADR-0019](0019-pods-read-through-a-graph-query-engine.md)).
* [**pod-tool**](../language/pod-tool.md): the unit that keeps one kind of a pod's content, such as notes.
* **inference provider**: a service that runs the language model the Assistant uses.
* [**private records**](../language/private-record.md): data that belongs to one user and is kept across that user's devices and nowhere else.

## The first release

The first release follows the first release of the product design, without undo. It differs from the design in these places:

| subject | product design | this ADR |
|---|---|---|
| pod chats | neither reads nor posts | reads, does not post (DR-4) |
| undoing the Assistant's changes | every change can be undone | no undo (DR-5) |
| sensitive values, such as a passport number | 3 kinds of government number reach the model masked to their last 4 characters, and in full when the user asks | values marked in ontology data never reach the model; the app shows them to the user (DR-6) |
| the Assistant's edits in a pod | look exactly like the user's own | carry a mark in their metadata (DR-2) |

Whether the Assistant is part of Version 1 is open.

## DR-1: The Assistant is an optional component with its own chat

### Context and Problem Statement

The Assistant is more than a chat window. It fills and manages the model's context, follows rules and instructions, manages prompts, queries pods and talks to an inference provider. How does it sit in the app?

### Decision Drivers

* The app must be fully usable by someone who does not want an assistant.
* The user needs one place to talk to it, whichever pods a request concerns.
* What the user says to the Assistant is secret from the members of their pods.

### Considered Options

* An optional component of its own, used through its own chat.
* A pod-tool.
* A participant in pods' chats.

### Decision Outcome

Chosen option: "An optional component of its own, used through its own chat", because it works across pods, which a pod-tool doesn't, and keeps the conversation out of every pod.

* **The Assistant is optional.** The app works with it disabled. It isn't expected to be optional at link time.
* **It is a crate of its own, made of several modules.** It is not a pod-tool.
* **The Assistant chat is the central unit of interaction.** It covers how the context is filled and managed, rules, instructions and prompt management.
* **The Assistant chat is not a pod's chat.** It belongs to no pod.
* **It is a service in the sense of a paid feature that other parties offer.**

**Example:** Alice asks in the Assistant chat when Ginger's next flea treatment is. The members of pod "Ginger" see neither the question nor the answer.

### Consequences

* Good, because a user who turns the Assistant off loses nothing else in the app.
* Good, because one conversation covers every pod the user gave it.
* Bad, because the Assistant needs a place of its own for its data (DR-7).

### Validation

The decision holds when every feature of the app other than the Assistant works with the Assistant disabled, and nothing from the Assistant chat appears in any pod's record store.

### Pros and Cons of the Options

#### An optional component of its own

* Good, because it can read several pods for one question.
* Bad, because it is a new kind of client beside the pod-tools.

#### A pod-tool

* Good, because pod-tools already have a way to register, version and keep data.
* Bad, because a pod-tool keeps one kind of content in a pod, and the Assistant works across pods and keeps nothing that pod members share.

#### A participant in pods' chats

* Good, because members could address it where they talk.
* Bad, because the user's requests would be seen by others, and the Assistant would have to interact with other users (DR-2).

### Open Questions

* **An identity of its own.** Whether the Assistant has one is to be decided in the pull request that brings this ADR, with pod-engine's maintainers, because it depends on the identity layer ([ADR-0017](0017-keri-identity-layer.md)).
* **Where the crate lives**, in pod-engine or outside it.

## DR-2: The Assistant acts as its user and for no one else

### Context and Problem Statement

The Assistant reads pods and changes them. With whose access, and in whose name?

### Decision Drivers

* The Assistant does for the user what the user could do by hand.
* Its changes can be told apart from the user's own.
* The user decides whether there is an Assistant, and which pods it works in.

### Considered Options

* It acts as the user, with the user's access.
* It joins pods as a member of its own.

### Decision Outcome

Chosen option: "It acts as the user, with the user's access", because only its user interacts with it, so no other member needs to tell it apart from the user in order to deal with it.

* **It reads and writes with the user's access.** It is not a pod member in the first release.
* **Only its user interacts with it.** One user's Assistant never interacts with another user. Acting as the user holds only while this is true.
* **Its edits are marked** as made on the user's behalf, in their metadata.
* **It is opt-in, and the user can turn it off for a pod.** How a pod shows that the Assistant is present belongs to the pod, and is outside this ADR.

**Example:** Alice turns the Assistant on, and turns it off for her pod "Travel". In pod "Ginger" it adds to a note, and the edit is Alice's, marked as made by her Assistant. Bob, a member of "Ginger", can't ask her Assistant anything.

### Consequences

* Good, because access to a pod is decided once, for the user, and the Assistant never has more.
* Good, because a pod's membership doesn't change when a member starts using an Assistant.
* Bad, because every write has to carry the mark, which pod-tools don't support today.
* Bad, because letting other users address the Assistant means revisiting this decision.

### Validation

The decision holds when the Assistant can do nothing in a pod that its user can't, every edit it makes carries the mark, and it reads nothing from a pod it is turned off for.

### Pros and Cons of the Options

#### It acts as the user

* Good, because pods need no new kind of member.
* Bad, because without the mark its edits would look like the user's own.

#### It joins pods as a member of its own

* Good, because every member would see who made a change.
* Bad, because every pod would need a second member for each user with an Assistant, with its own keys, role and removal.

### Open Questions

* **Who sees the mark.** A mark in a shared pod's record reaches every member, who then knows the user has an Assistant. Keeping it among the user's private records shows it only to the user.

## DR-3: Inference comes from one provider the user chooses, and embeddings are made on the device

### Context and Problem Statement

The Assistant needs a language model to answer and embeddings to search by meaning. Where do they run, who pays, and which of the user's devices does the work?

### Decision Drivers

* Tests did not give a usable language model on the device.
* A user who wants full privacy can have it.
* The user always knows where their messages go.
* The same work is not done twice when devices sync.

### Considered Options

* Language models run at an inference provider, and embeddings are made on the device.
* Both run at an inference provider.
* Both run on the device.

### Decision Outcome

Chosen option: "Language models run at an inference provider, and embeddings are made on the device", because a phone can make embeddings but not run a good enough language model, and indexing a pod then sends none of it away.

* **No language model runs on the device.** Providers are reached through adapters: Claude with the user's own API key, billed to them; Mee Foundation's inference service; or the user's own inference service, for full privacy, which advanced users can install on their own hardware.
* **One subscription is active at a time.** The user can pause or cancel one and enable another.
* **With a billed provider the Assistant is a subscription feature.** It is unavailable while the subscription is inactive, which for an API key means it has run out of credits. The Assistant knows this and says so. Ending a subscription deletes nothing.
* **The user's own service that can't be reached is an error,** handled as one.
* **Embeddings are made on the device,** and two devices don't compute the same one.
* **A request is processed where it was asked.** It is tagged, so a synced copy isn't answered again.

**Example:** Alice asks a question on her phone. The phone sends it to the provider, and her laptop, which receives the chat by sync, sends nothing.

### Consequences

* Good, because there is one place the user's messages go, and the user chose it.
* Good, because pod texts are not sent out just to be indexed.
* Bad, because with Claude or Mee Foundation's service, the pod content the Assistant reads goes to a third party.
* Bad, because making embeddings costs time and memory on the phone.
* Bad, because a question asked on a device without a connection waits, even if another of the user's devices has one.

### Validation

The decision holds when no language model runs on the device, one request reaches the provider once however many devices the user has, and a lapsed subscription leaves all Assistant data in place.

### Pros and Cons of the Options

#### Language models at a provider, embeddings on the device

* Good, because indexing works without a provider.
* Bad, because a user with a capable computer still needs a provider or a service they install.

#### Both at a provider

* Good, because the phone does no model work.
* Bad, because every pod text is sent out to be indexed, and a provider without an embedding model, such as Anthropic, means a second provider.

#### Both on the device

* Good, because nothing leaves the device.
* Bad, because no tested language model was good enough on a phone.

### Open Questions

* **Which device embeds a record that arrives from another member.** A request has a natural choice, the device it was asked on. A synced record reaches all of the user's devices.
* **A device without a connection, linked to one with a connection.** Passing the request on is left for later.

## DR-4: The Assistant reads the user's pods through the graph query engine

### Context and Problem Statement

The Assistant answers questions from what the user's pods hold. How does it read them, and what happens to what it derived when its access ends?

### Decision Drivers

* It reads only the pods it was given access to.
* It can find content by meaning as well as by type and field.
* What it derived from a pod doesn't stay after the user leaves that pod.

### Considered Options

* The same query API as the pod-tools use.
* A query API of its own.

### Decision Outcome

Chosen option: "The same query API as the pod-tools use", because it needs one set of access rules and one set of tests. A separate API is to be tried as well.

* **The Assistant is a client of the graph query engine.** It reads across the pods it has access to, and the engine keeps it to them ([ADR-0019](0019-pods-read-through-a-graph-query-engine.md), DR-3).
* **It can use vector similarity search** to help answer questions.
* **It answers while embeddings are still being made,** and says the data may be incomplete.
* **It reads pod chats and does not post in them.** This applies if pods have a chat.
* **Leaving a pod ends its access to it** and removes what it derived from the pod: search index entries, embeddings and memory entries. The Assistant chat's history is kept.

**Example:** Alice leaves pod "Ginger". Her Assistant no longer finds Ginger's notes by any search, and its earlier answer about the flea treatment is still in her chat history.

### Consequences

* Good, because access to pods is enforced in one place for pod-tools and the Assistant alike.
* Bad, because everything derived has to record which pod it came from.
* Bad, because the chat history can still quote a pod the user left, and recent history is sent to the model with later messages.

### Validation

The decision holds when a pod outside the Assistant's grant contributes nothing to its reads, and after leaving a pod nothing derived from it is left apart from the chat history.

### Pros and Cons of the Options

#### The same query API as the pod-tools use

* Good, because there is one API to secure and test.
* Bad, because the Assistant's needs may not fit an API shaped by pod-tools.

#### A query API of its own

* Good, because it could be shaped around questions that span pods.
* Bad, because every access rule would have to hold in two places.

### Open Questions

* **Links into a pod the user left.** A link that could be followed before would have to show that it can't be followed now. The Assistant chat has no such links in the first release.
* **A check on answers.** Whether an answer passes a check before it is shown is open.

## DR-5: The Assistant changes pod data only through pod-tools, and the user confirms

### Context and Problem Statement

A language model can misread a request, and a change to a shared pod reaches every member. What may the Assistant change, and who checks it?

### Decision Drivers

* A pod's data comes only from pod-tools ([ADR-0020](0020-pod-tools-write-replace-and-remove-their-own-graph-data.md), DR-1).
* The user sees a change before it happens, unless it is one that can do no harm to others or to what is already there.
* Content of one pod does not reach the members of another by accident.

### Considered Options

* The user confirms changes, and changes are logged, without undo.
* The same with undo, as the product design has it.
* The Assistant makes changes without confirmation.

### Decision Outcome

Chosen option: "The user confirms changes, and changes are logged, without undo", because confirmation is what stops a wrong change in the first release.

* **The Assistant changes pod data only through pod-tools,** which describe their API to it ([ADR-0028](0028-pod-tools-describe-their-api-to-the-assistant.md)).
* **The user confirms changes,** except the cases the product design makes without confirmation, such as recording a claim the user stated where no other member sees it and no value is overwritten.
* **Changes are logged.**
* **There is no undo in the first release.**
* **Content read in one pod reaches another only by a plan the user confirms.** This is a guardrail, and no feature is built around it.

**Example:** Alice asks to add the vet's phone number from pod "Ginger" to the note of pod "Travel". The Assistant shows a plan that names who will see it, and writes the note when Alice confirms.

### Consequences

* Good, because no change that others see happens without the user's yes.
* Bad, because a wrong change the user confirmed has to be repaired by hand.
* Bad, because confirming every change takes the user's attention.

### Validation

The decision holds when the Assistant has no way to write a pod other than a pod-tool's operation, no change outside the listed cases runs without a confirmation, and every change is in the log.

### Pros and Cons of the Options

#### Confirmation and a log, without undo

* Good, because it is much less to build than undo.
* Bad, because the log says what changed and can't restore it.

#### Confirmation, a log and undo

* Good, because a mistake is cheap to repair.
* Bad, because undo has to restore what each pod-tool changed, and refuse when the data changed since.

#### No confirmation

* Good, because the Assistant is faster to use.
* Bad, because without undo a wrong change to shared data reaches every member with no way back.

## DR-6: Only the user instructs the Assistant, and sensitive values never reach the model

### Context and Problem Statement

The Assistant reads text that other members wrote, and values such as passport numbers. Some of that text may be phrased as an instruction, and everything in the model's context goes to the inference provider.

### Decision Drivers

* Another member can't make the user's Assistant act.
* A sensitive value stays on the user's devices.
* The user can still see their own values through the Assistant.

### Considered Options

* Only the user's messages are instructions, and sensitive values are left out of what is sent to inference.
* Sensitive values are sent masked, and in full when the user asks, as the product design has it.

### Decision Outcome

Chosen option: "Only the user's messages are instructions, and sensitive values are left out of what is sent to inference", because the user can be shown a value without the model ever receiving it.

* **Only the user's own messages in the Assistant chat are instructions.** Everything else is information, including another member's message in a pod chat that addresses the Assistant. This is a first protection against prompt injection, not a complete one.
* **Ontology data marks which values are sensitive.** The first release leaves them out of everything sent to inference, earlier chat turns included. Masking or anonymizing them may come later.
* **The app can show a sensitive value to the user** in the Assistant chat, when the model asks for it to be shown. The model never receives it.

**Example:** Alice asks for the second digit of her passport number. The Assistant has the app show the number in the chat and answers that it can't see it, and that it is shown only to her.

### Consequences

* Good, because the provider never receives a marked value from a pod.
* Bad, because the Assistant can't answer anything that depends on what a sensitive value contains.
* Bad, because the mark is on ontology data, so a passport number written into the text of a note or a chat message still reaches the model.

### Validation

The decision holds when a test that records everything sent to inference finds no marked value in it, including after the value was shown to the user, and an instruction written into a pod note changes nothing.

### Pros and Cons of the Options

#### Left out of what is sent to inference

* Good, because the provider receives nothing of the value.
* Bad, because the model can't tell 2 records apart by the value.

#### Sent masked, and in full on request

* Good, because the model can answer questions about the value.
* Bad, because the full value reaches the provider whenever the user asks about it.

### Open Questions

* **A value the user types into the Assistant chat.** Whether it is filtered before it is sent is open.

## DR-7: What the Assistant creates and derives is the user's private data

### Context and Problem Statement

The Assistant keeps a chat history, memory and a log of its changes, and derives data such as embeddings from pods. Who does this data belong to, and where does it live?

### Decision Drivers

* The user has the same Assistant on each of their devices.
* No one else receives this data.
* It belongs to the user, whatever identity the Assistant turns out to have.

### Considered Options

* A store of private records that syncs among the user's devices and is not divided into pods.
* A hidden pod of one member.
* The record stores of the pods the data came from.

### Decision Outcome

Chosen option: "A store of private records", because it follows the user across devices and carries no rules of membership.

* **Everything the Assistant creates, gathers, collects or derives belongs to the user.**
* **It syncs with the user's data,** among the user's devices and nowhere else.
* **It is kept as private records,** reached through the data access layer ([ADR-0022](0022-pod-tools-reach-the-record-store-through-a-data-access-layer.md)), and not divided into pods.
* **A hidden pod is an acceptable fallback,** provided it has none of a pod's meaning: no one else can join it.

**Example:** Alice asks a question on her laptop and reads the answer later on her phone. No member of any of her pods receives either.

### Consequences

* Good, because leaving a pod or losing a member never touches this data by accident.
* Bad, because no store of private records exists, so the data can't sync until one is built.

### Validation

The decision holds when the Assistant's data appears on each of the user's devices and in no pod's record store.

### Pros and Cons of the Options

#### A store of private records

* Good, because it is what private data needs and no more.
* Bad, because it has to be built.

#### A hidden pod of one member

* Good, because pods already sync.
* Bad, because a pod brings membership, invitations and roles that this data must never use.

#### The record stores of the pods

* Good, because data would leave with its pod.
* Bad, because every member of a pod reads everything in it.
