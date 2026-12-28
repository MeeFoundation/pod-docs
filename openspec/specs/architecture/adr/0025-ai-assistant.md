---
status: proposed
date: 2026-12-28
---
# The Assistant: what it is, what it reads and changes, and who owns its data

> proofread by Max. Changes made by Claude on 2026-12-28 await proofread.

This ADR holds the decision records about the Assistant: an AI agent that works for one user and helps them keep and organize what is in their pods. What the user sees and can ask it is described in the product design, [elepod-app `assistant.md`](https://github.com/MeeFoundation/elepod-app/blob/main/assistant.md). How pod-tools describe their API to the Assistant is [ADR-0028](0028-pod-tools-describe-their-api-to-the-assistant.md), and the private record store it keeps its data in is [ADR-0027](0027-private-record-store.md).

## Terms

* **app**: what a user installs. It links pod-engine.
* [**pod-engine**](../language/pod-engine.md): the library an app links. It ships the record store, the graph query engine and the pod-tools.
* **graph query engine**: the part of pod-engine that holds the graph and answers queries over it ([ADR-0019](0019-pods-read-through-a-graph-query-engine.md)).
* [**pod-tool**](../language/pod-tool.md): the unit that keeps one kind of a pod's content, such as notes.
* **inference provider**: a service that runs the language model the Assistant uses.
* [**private records**](../language/private-record.md): data that belongs to one user and is kept across that user's devices and nowhere else.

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

Chosen option: "An optional component of its own, used through its own chat", because it works across pods, and keeps the conversation out of every pod.

* **The Assistant is optional.** The app works with it disabled. It isn't expected to be optional at link time.
* **It is a crate of its own in pod-engine, `crates/assistant`,** made of several modules.
* **It is not a pod-tool,** because it keeps no kind of a pod's content. To the graph query engine it is a client like any pod-tool (DR-4).
* **It has no identity of its own.** It runs on the user's devices and acts with the user's identity (DR-2).
* **A desktop and a phone have the same Assistant,** with the same features. It is designed for the desktop first, where it can work in the background.
* **The Assistant chat is the central unit of interaction.** It covers how the context is filled and managed, rules, instructions and prompt management.
* **The Assistant chat is not a pod's chat.** It belongs to no pod.
* **It is a service in the sense of a paid feature that other parties offer.**

**Example:** Alice asks in the Assistant chat when Ginger's next flea treatment is. The members of pod "Ginger" see neither the question nor the answer.

### Consequences

* Good, because a user who turns the Assistant off loses nothing else in the app.
* Good, because one conversation covers every pod the user gave it.
* Bad, because the Assistant needs a place of its own for its data (DR-8).
* Bad, because a phone limits work in the background, which may force the Assistant to do less there.

### Validation

The decision holds when every feature of the app other than the Assistant works with the Assistant disabled, and nothing from the Assistant chat appears in any pod's record store.

### Pros and Cons of the Options

#### An optional component of its own

* Good, because the Assistant sees what its user sees and only its user reads the chat, so what it draws from one pod is not shown to the members of another.
* Bad, because it is a component of its own to build and version beside the pod-tools.
* Bad, because members don't see its answers where they talk.

#### A pod-tool

* Good, because pod-tools already have a way to register, version and keep data.
* Bad, because a pod-tool keeps a kind of a pod's content in the pod, and the Assistant keeps none: its data is its user's alone (DR-8), and it changes pod data through other pod-tools (DR-5).

#### A participant in pods' chats

Only its user can ask it, and the other members' messages are context to it.

* Good, because the user can ask where the members talk, and they see the answer, as with "Assistant, please tell us when the boarding time for the trip is".
* Bad, because an answer can disclose to the members what it drew from pods they are not members of.
* Bad, because the user and each other member may see different data, so what an answer may disclose is hard to manage. In a chat of its own, the Assistant sees what its user sees.

## DR-2: The Assistant acts as its user and for no one else

### Context and Problem Statement

The Assistant reads pods and changes them. With whose access, and in whose name?

### Decision Drivers

* The Assistant does for the user what the user could do by hand.
* The user can tell what the Assistant derived from what they entered.
* Other members don't learn from a pod's records whether the user has an Assistant.
* The user decides whether there is an Assistant, and which pods it works in.

### Considered Options

* It acts as the user, with the user's access.
* It joins pods as a member of its own.

### Decision Outcome

Chosen option: "It acts as the user, with the user's access", because only its user interacts with it, so no other member needs to tell it apart from the user in order to deal with it.

* **It reads and writes with the user's access.** It is not a pod member.
* **Only its user interacts with it.** One user's Assistant never interacts with another user. Acting as the user holds only while this is true.
* **What the Assistant writes says where it came from:** derived by the Assistant, or entered by the user.
* **Only the user sees that.** It is kept among the user's [private records](0027-private-record-store.md), and in the pod the change is the user's.
* **It is opt-in, and the user can turn it off for a pod.** How a pod shows that the Assistant is present belongs to the pod, and is outside this ADR.

**Example:** Alice turns the Assistant on, and turns it off for her pod "Travel". In pod "Ginger" it adds to a note a summary it made of the vet's instructions. Bob, a member of "Ginger", sees an edit by Alice, and can't ask her Assistant anything. Alice's devices show that the Assistant derived the summary.

### Consequences

* Good, because access to a pod is decided once, for the user, and the Assistant never has more.
* Good, because a pod's membership doesn't change when a member starts using an Assistant.
* Good, because other members can't tell from a pod's records that a member uses an Assistant.
* Bad, because where a change came from is kept beside the pod's record and has to stay in step with it.
* Bad, because other members can't tell what an Assistant derived.
* Bad, because letting other users address the Assistant means revisiting this decision.

### Validation

The decision holds when the Assistant can do nothing in a pod that its user can't, where each of its changes came from is recorded in the user's private records and nowhere in the pod, and it reads nothing from a pod it is turned off for.

### Pros and Cons of the Options

#### It acts as the user

* Good, because pods need no new kind of member.
* Bad, because other members can't tell its edits from the user's own.

#### It joins pods as a member of its own

* Good, because every member would see who made a change.
* Bad, because every pod would need a second member for each user with an Assistant, with its own keys, role and removal.

### Open Questions

* **Dictated changes.** Whether a change that the user states in words and the Assistant writes counts as entered by the user or derived is open.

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

Chosen option: "Language models run at an inference provider, and embeddings are made on the device", because a phone can make embeddings but not run a good enough language model, and building the search index then sends no pod content anywhere.

* **No language model runs on the device.** Providers are reached through adapters: Claude with the user's own API key, billed to them; Mee Foundation's inference service; or the user's own inference service, for full privacy, which advanced users can install on their own hardware.
* **One subscription is active at a time.** The user can pause or cancel one and enable another.
* **With a billed provider the Assistant is a subscription feature.** It is unavailable while the subscription is inactive, which for an API key means it has run out of credits. The Assistant knows this and says so. Ending a subscription deletes nothing.
* **The user's own service that can't be reached is an error,** handled as one.
* **Embeddings are made on the device,** and two devices don't compute the same one.
* **A user's devices embed everything the user can reach in their pods,** what other members wrote included. Embeddings aren't shared between users, so nobody else can supply them, and embedding only what the user wrote would leave holes in what search and the Assistant find. How the vectors fit on a device is open ([ADR-0027](0027-private-record-store.md)).
* **A request is processed where it was asked.** It is tagged, so a synced copy isn't answered again.

**Example:** Alice asks a question on her phone. The phone sends it to the provider, and her laptop, which receives the chat by sync, sends nothing.

### Consequences

* Good, because there is one place the user's messages go, and the user chose it.
* Good, because building the search index sends no pod content to a provider. Only what the Assistant reads to answer a request is sent.
* Bad, because with Claude or Mee Foundation's service, the pod content the Assistant reads goes to a third party.
* Bad, because making embeddings costs time and memory on the phone.
* Bad, because a question asked on a device without a connection waits, even if another of the user's devices has one.

### Validation

The decision holds when no language model runs on the device, one request reaches the provider once however many devices the user has, and a lapsed subscription leaves all Assistant data in place.

### Pros and Cons of the Options

#### Language models at a provider, embeddings on the device

* Good, because indexing works without a provider.
* Good, because features that need the index and no language model, such as search, still work.
* Bad, because a user with a capable computer still needs a provider or a service they install.

#### Both at a provider

* Good, because the phone does no model work.
* Bad, because building the search index sends all pod text to the provider, and a provider without an embedding model, such as Anthropic, means a second provider.

#### Both on the device

* Good, because nothing leaves the device.
* Bad, because no tested language model was good enough on a phone.

### Open Questions

* **Which of the user's devices embeds a record.** Sync brings a record to all of them, and only one should embed it. For a request the device is clear: the one it was asked on.
* **A device without a connection, linked to one with a connection.** Whether the request is passed to the connected device is open. The case needs an unusual network situation.

## DR-4: The Assistant reads the user's pods through the graph query engine

### Context and Problem Statement

The Assistant answers questions from what the user's pods hold. How does it read them, and what happens to what it derived when its access ends?

### Decision Drivers

* It reads only the pods it was given access to.
* It can find content by meaning as well as by type and field.
* It can work across every pod it was given at once.
* What it derived from a pod doesn't stay after the user leaves that pod.

### Considered Options

* The same query API as the pod-tools use.
* A query API of its own.

### Decision Outcome

Chosen option: "The same query API as the pod-tools use", because it needs one set of access rules and one set of tests.

* **The Assistant is a client of the graph query engine.** The engine grants each client a set of pods and doesn't tell the Assistant from a pod-tool. The Assistant's set is the pods the user gave it, and it reads them all at once ([ADR-0019](0019-pods-read-through-a-graph-query-engine.md), DR-3).
* **It can use vector similarity search** to help answer questions. The engine holds the search to the same pods, also where the embeddings of all the user's pods are searched together.
* **It answers while embeddings are still being made,** and says the data may be incomplete.
* **It reads pod chats and does not post in them.**
* **When the user leaves a pod, or is removed from it, the Assistant's access to it ends,** and what it derived from the pod is removed: search index entries, embeddings and memory entries. The Assistant chat's history is kept.

**Example:** Alice gave her Assistant 12 of her 13 pods. A search by meaning returns nothing from the 13th, however close its embeddings are to the question. She then leaves pod "Ginger". Her Assistant no longer finds Ginger's notes by any search, and its earlier answer about the flea treatment is still in her chat history.

### Consequences

* Good, because access to pods is enforced in one place for pod-tools and the Assistant alike.
* Bad, because everything derived has to record which pod it came from.
* Neutral, because the chat history can still quote a pod the user left, and recent history is sent to the model with later messages.

### Validation

The decision holds when a pod outside the Assistant's grant contributes nothing to its reads, and after the user leaves a pod or is removed, nothing derived from it is left apart from the chat history.

### Pros and Cons of the Options

#### The same query API as the pod-tools use

* Good, because there is one API to secure and test.
* Bad, because the Assistant's needs may not fit an API shaped by pod-tools.

#### A query API of its own

* Good, because it could be shaped around questions that span pods.
* Bad, because every access rule would have to hold in two places.

### Open Questions

* **Links into a pod the user left.** A link that could be followed before has to show that it can't be followed now.
* **Data from long ago.** How far back the Assistant reaches is open. It can search everything its pods hold, know only the last days, such as 7, or know only what happened while it was enabled. The 2 narrower options are easier to serve, and give up questions about older history.
* **A check on answers.** Whether an answer passes a check before it is shown is open.

## DR-5: The Assistant changes pod data only through pod-tools, and the user confirms

### Context and Problem Statement

A language model can misread a request, and a change to a shared pod reaches every member. What may the Assistant change, and who checks it?

### Decision Drivers

* A pod's data comes only from pod-tools ([ADR-0020](0020-pod-tools-write-replace-and-remove-their-own-graph-data.md), DR-1).
* The user sees a change before it happens, unless it is one that can do no harm to others or to what is already there.
* A wrong change can be taken back.
* Content of one pod does not reach the members of another by accident.

### Considered Options

* The user confirms changes, changes are logged, and each can be undone.
* Confirmation and a log, without undo.
* The Assistant makes changes without confirmation.

### Decision Outcome

Chosen option: "The user confirms changes, changes are logged, and each can be undone", because confirmation stops a wrong change before others see it, and undo takes back one that the user let through.

* **The Assistant changes pod data only through pod-tools,** which describe their API to it ([ADR-0028](0028-pod-tools-describe-their-api-to-the-assistant.md)).
* **The user confirms changes,** except the cases the product design makes without confirmation, such as recording a claim the user stated where no other member sees it and no value is overwritten.
* **Changes are logged.**
* **Every change the Assistant makes can be undone.**
* **Content read in one pod reaches another only by a plan the user confirms.** This is a guardrail, and no feature is built around it.
* **Signing is a question of its own.** A change to a pod is signed with the user's key, which the Assistant can use only while the user's session is open. Without a session it keeps the change as a draft, one that needs no confirmation included, and writes it after the user approves it. The user can approve several drafts at once.
* **The Assistant may prepare suggestions,** such as a fact it inferred. A suggestion is no pod's data until the user accepts it, and accepted, it is the user's own claim.

**Example:** Alice asks to add the vet's phone number from pod "Ginger" to the note of pod "Travel". The Assistant shows a plan that names who will see it, and writes the note when Alice confirms. While she is away it also prepares a suggestion, that Dan is her wife's brother, and records it only after Alice says yes.

### Consequences

* Good, because no change that others see happens without the user's yes.
* Good, because a mistake is cheap to repair.
* Bad, because undo has to restore what each pod-tool changed, and refuse when the data changed since.
* Bad, because confirming every change takes the user's attention.
* Bad, because a change prepared while the user is away waits for them.

### Validation

The decision holds when the Assistant has no way to write a pod other than a pod-tool's operation, no change outside the listed cases runs without a confirmation, nothing is written without the user's open session, every change is in the log and can be undone, and no suggestion is in a pod before the user accepted it.

### Pros and Cons of the Options

#### Confirmation, a log and undo

* Good, because a wrong change is both hard to make and easy to take back.
* Bad, because every pod-tool has to be able to restore what it changed.

#### Confirmation and a log, without undo

* Good, because a pod-tool need not restore anything.
* Bad, because the log says what changed and can't restore it.

#### No confirmation

* Good, because the Assistant is faster to use.
* Bad, because a wrong change to shared data reaches every member before anyone checks it, undo or not.

## DR-6: Only the user instructs the Assistant

### Context and Problem Statement

The Assistant reads text that other members wrote, and some of it may be phrased as an instruction. Whose words does it act on?

### Decision Outcome

**Only the user's own messages in the Assistant chat are instructions.** Everything else is information, including another member's message in a pod chat that addresses the Assistant. This protects against prompt injection only in part.

### Validation

The decision holds when an instruction written into a pod note changes nothing.

## DR-7: Sensitive values are not disclosed to third parties

### Context and Problem Statement

Everything in the model's context goes to the inference provider. Pods hold personal data, such as John Smith's address on Long Highway 23 in Orlando, and sensitive information, such as his Gmail password. What may reach a third party?

### Decision Drivers

* Sensitive information is not disclosed to third parties.
* The Assistant can answer about the user's life, which is full of personal data.
* The user can still see their own values through the Assistant.

### Considered Options

* Values marked as sensitive are not disclosed, and personal data is sent.
* Personal data is withheld as well.
* Sensitive values are sent in full when the user asks, as the product design has it.

### Decision Outcome

Chosen option: "Values marked as sensitive are not disclosed, and personal data is sent", because the Assistant needs names and addresses to be of use, and the user can be shown a sensitive value without a third party receiving it.

* **Personal data and sensitive information are different things.** Personal data says who someone is or where to find them, such as a name or an address. Sensitive information gives access or does harm in the wrong hands, such as a password or a passport number.
* **Personal data is sent to the inference provider** when a request needs it.
* **Ontology data marks which values are sensitive.**
* **A marked value is not disclosed to third parties,** in earlier chat turns too. Leaving it out of what is sent to inference, masking it and anonymizing it are ways to do that, and which to use is open.
* **The app can show a sensitive value to the user** in the Assistant chat, when the model asks for it to be shown. Showing it sends nothing to the model.
* **Only marked values are held back.** A password typed into a note or a chat message carries no mark and is sent like any other text. Holding it back would take scanning and analysis of content.

**Example:** John Smith asks for the second digit of his passport number, which is marked. The Assistant has the app show the number in the chat and answers that it can't see it. His address on Long Highway 23 is sent to the provider. So is his Gmail password, which he typed into a note.

### Consequences

* Good, because an inference provider never receives a marked value from a pod.
* Bad, because personal data reaches a third party when the provider is one.
* Bad, because the Assistant can't answer anything that depends on what a sensitive value contains.
* Bad, because a sensitive value in free text reaches the model.

### Validation

The decision holds when a test that records everything sent to inference finds no marked value in it, including after the value was shown to the user.

### Pros and Cons of the Options

#### Marked values are not disclosed, and personal data is sent

* Good, because the values the ontology knows to be sensitive are held back, and the Assistant can still answer about people and places.
* Bad, because it misses what is typed into free text.

#### Personal data is withheld as well

* Good, because a provider learns much less about the user.
* Bad, because the Assistant couldn't answer about people or places.

#### Sent in full when the user asks

* Good, because the model can answer questions about the value.
* Bad, because the full value reaches the provider whenever the user asks about it.

### Open Questions

* **Sensitive values in free text.** A note, a pod chat message and the Assistant chat can each hold one. Whether they are scanned for them is open.
* **What a mask may keep.** The product design keeps the last 4 characters of a government number. Whether that discloses the value is open.
* **The user's own inference service** is no third party. Whether it receives sensitive values is open.

## DR-8: What the Assistant creates and derives is the user's private data

### Context and Problem Statement

The Assistant keeps a chat history, memory, a log of its changes, where each change came from and the suggestions it made, and derives data such as embeddings from pods. Who does this data belong to, and where does it live?

### Decision Drivers

* The user has the same Assistant on each of their devices.
* No one else receives this data.
* It belongs to the user, as the Assistant has no identity of its own.
* The Assistant answers across pods, and about one pod when asked.

### Considered Options

* It is the user's, kept in the private record store.
* It is kept in the record stores of the pods the data came from.

### Decision Outcome

Chosen option: "It is the user's, kept in the private record store", because it follows the user across devices and no pod member receives it.

* **Everything the Assistant creates, gathers, collects or derives belongs to the user.**
* **It is stored in the private record store** ([ADR-0027](0027-private-record-store.md)).
* **Suggestions are kept with the user's answers,** so a rejected one isn't suggested again. A rejection is part of this history, and no pod gets a fact that says the opposite.
* **The Assistant works with it across pods,** and can limit a question to one pod: "what is related to X in pod P" is answered by filtering on the pod.

**Example:** Alice asks on her laptop what she has noted about flea treatment, and the Assistant answers from all her pods. She then asks about pod "Ginger" alone, and reads both answers later on her phone. No member of any of her pods receives them.

### Consequences

* Good, because one question can draw on every pod the Assistant was given.
* Bad, because what came from a pod is kept apart from it, and has to be removed when the user's access to the pod ends.

### Validation

The decision holds when the Assistant's data appears on each of the user's devices and in no pod's record store, and a question limited to one pod draws on nothing from another.

### Pros and Cons of the Options

#### The user's, in the private record store

* Good, because the data stays with the user when a pod's membership changes.
* Bad, because it is a second kind of store beside the pods'.

#### In the record stores of the pods

* Good, because pods already sync.
* Bad, because every member of a pod reads everything in it.
