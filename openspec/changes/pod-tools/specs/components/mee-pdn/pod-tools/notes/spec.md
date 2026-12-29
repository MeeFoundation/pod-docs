# Notes

> Created by Claude; not proofread yet.

## Purpose

What a note is and how every reader folds it into the same text ([ADR-0023](../../../../architecture/adr/0023-pod-tools-that-apps-share-ship-in-pod-engine.md)). A note is a text the members of a pod edit together: a [mergeable-document](../mergeable-documents/spec.md) whose placer wrote a note header with its title, the first in the store's order standing, and whose other operations are batches of edits. Each character the note ever held is a node of a causal tree: an insert hangs a run of characters after the character it was typed after, a delete hides characters and keeps them in the tree, and a style step sets one attribute of some characters. The text is a walk of the tree, ordered by Lamport clocks, so it reads the same on every device whatever order the batches arrived in, and no wall clock orders anything. Rich text has three attributes: bold, italic and underline. Notes reflect every note, folded, into their zone of the graph through the graph query engine's interface ([ADR-0019](../../../../architecture/adr/0019-pods-read-through-a-graph-query-engine.md)), where readers read it; the type a note is written as is the host's.

This capability is a throwaway prototype, not the full notes. What the platform's mergeable-documents are merged by is open, and Automerge is the library expected for them.

A name in a note is plain text. Name suggestions, and mentions that keep a subject ([ADR-0021](../../../../architecture/adr/0021-subject-creation-ux.md)), are left for later.

## ADDED Requirements

### Requirement: A note's operations have one layout

A note's operations SHALL have the layout below, version 2, integers big-endian. An operation off the layout in any byte, trailing bytes included, SHALL be malformed, and a writer SHALL write no operation a reader would refuse.

Every operation starts with:

| offset | size | field |
|---|---|---|
| 0 | 4 | magic `NOTE` |
| 4 | 1 | version, 2 |
| 5 | 1 | kind: 0 header, 1 batch |

A header goes on with the time it was placed, a u64 of milliseconds since 1970 by the placer's clock, and then the title: 1 to 200 bytes of UTF-8 with no control character. A note has no operation that changes its title, and where its placer wrote more than one header, the first in the order the record store lists them stands.

A batch goes on with:

| size | field |
|---|---|
| 16 | batch id: the first 8 bytes of the BLAKE3 hash of the writer's `PdnId`, then 8 random bytes |
| 8 | time: milliseconds since 1970 by the writer's clock |
| 2 | step count, at least 1 |
| … | the steps |

A step is its kind's byte and then:

| kind | fields |
|---|---|
| 0 insert | Lamport u64, parent, style u8 (bits: 1 bold, 2 italic, 4 underline; no other bit), text: u32 length and UTF-8, not empty |
| 1 delete | span count u16, at least 1, then the spans |
| 2 style | Lamport u64, attribute u8 (0 bold, 1 italic, 2 underline), on u8 (0 or 1), span count u16, at least 1, then the spans |

A parent is the byte 0 for the start of the note, or the byte 1, a batch id and a u32 scalar index. A span is a batch id, a u32 first index and a u32 end index, which is exclusive and greater than the first.

**Example:** the header of the note "Trip", placed at 1,761,670,000,000 ms, is the 18 bytes `4e4f5445 02 00 0000019a2bb6ed80 54726970`: magic, version, kind, time, title.

#### Scenario: The shared vectors read alike

- **WHEN** the 20 operations of the shared vectors are decoded
- **THEN** the header and the batch decode as the operations they name and encode back to the same bytes, and each of the 18 malformed operations is refused

#### Scenario: A writer writes no operation a reader would refuse

- **WHEN** a batch with an insert of no text, a batch with an empty span, a batch with no step, and a header with a title of 201 bytes are encoded
- **THEN** none is encoded

### Requirement: Every reader folds a note into the same text

A reader SHALL fold a note's batches into its text by these rules, and the text SHALL be the same whatever order the batches arrived in:

- A character is one Unicode scalar, named by its batch's id and its index among the scalars the batch inserted, counted across its insert steps in order.
- An insert step hangs its run after its parent: the run's first scalar is a child of the parent, and each following scalar a child of the one before it.
- The text is a depth-first walk of the tree from the start. A character's children go newest first, by Lamport, then batch id, then the step's index in its batch.
- A delete step hides the characters of its spans, and they stay in the tree: a later insert may hang off a hidden character.
- Each attribute of each character is a register of its own, set by the newest style step on it, by Lamport, batch id and step index. An insert's style holds until a style step on that attribute.
- A span reaches only the characters its batch inserted.
- A run whose parent is not held stays unseen until it is.
- A batch whose id does not start with its writer's 8 bytes is malformed, so no writer can use another's batch id. Of one writer's batches under one id, the first in the store's order counts.

A new step SHALL take a Lamport one above the greatest the writer has seen in the note, or that greatest value itself where the layout holds none above it. Folding SHALL cost in proportion to the note's operations and characters, so spans laid over one another cost no more than one.

**Example:** Alice writes "Hello world" in batch A with Lamport 1. Bob, having read it, inserts "brave " after the space, with Lamport 2, while Alice, before reading Bob's insert, makes "world" bold with Lamport 2. The space now has two children, Bob's "brave " and the rest of Alice's run, and Bob's is newer, so every reader shows "Hello brave world" with "world" in bold.

#### Scenario: A batch under another member's id is not read

- **WHEN** Alice writes "Hello" in a note, and Bob appends a batch of "Bye" under the id of her batch
- **THEN** every reader still reads "Hello" and counts 1 malformed operation, and the notes capability refuses to write such a batch for Bob

#### Scenario: A shared batch is read under its writer alone

- **WHEN** the batch of the shared writer cases is read as written by the member whose 8 bytes its id starts with, and then by another member
- **THEN** it is read under the first, and counted as malformed under the second

#### Scenario: The shared folds read alike in either order

- **WHEN** each of the 6 shared folds is folded in the order given and in reverse
- **THEN** both orders give the fold's text and its style per character

#### Scenario: Concurrent styles on one text both hold

- **WHEN** one writer makes "world" bold and another makes it italic, each with Lamport 2, and the steps arrive in either order
- **THEN** every character of "world" is bold and italic

#### Scenario: The later style step on one attribute wins

- **WHEN** a style step with Lamport 3 turns bold off "ab" and one with Lamport 2 turns it on, arriving in either order
- **THEN** "ab" is not bold

#### Scenario: Spans laid over one another cost no more than one

- **WHEN** a note of 200,000 characters has two style steps of 10,000 spans each and a delete of 10,000 spans, every span covering nearly the whole text
- **THEN** it folds to the text and styles one span of each would give, without taking 2,000,000,000 characters apart

#### Scenario: Two members editing one note read the same text

- **WHEN** Alice writes "Hello world" in a note of a pod, and once Bob has read it, Alice makes "world" bold while Bob inserts "brave " after the space
- **THEN** both read "Hello brave world" with "world" in bold

### Requirement: An editor's changes become steps

A writer SHALL turn an editor's changes into the steps of the batch being typed, and a batch SHALL go out as one operation:

- A replaced range becomes a delete step for the characters it held, and an insert step after the character before it.
- A key typed right after the batch's last character, with no newer step seen since, extends that insert step rather than adding one.
- A change of style becomes one style step per attribute and value that changed, for the characters it changed on. An attribute the change did not touch is not written.
- A whole new text the editor hands over at once becomes one replace: the characters between the text's common start and common end with the note's are deleted, and the new middle is inserted after the character before them, in that character's style.

A batch SHALL be due from 1,000 steps or 256 KiB on, whether or not the editor paused. A batch over 1,048,576 bytes, what one operation of a mergeable-document takes on a phone, SHALL NOT be written. When a batch goes out otherwise, and how a failed write is tried again, are the host's.

**Example:** Alice types "Hello" key by key after the start of an empty note. Her batch holds one insert step, of "Hello" with Lamport 1, rather than five.

#### Scenario: Keys typed in a row extend one step

- **WHEN** a writer types "H", "e", "l", "l" and "o", each after the one before
- **THEN** the batch holds one insert step of "Hello"

#### Scenario: A step after a remote edit takes a greater Lamport

- **WHEN** a writer types after reading a batch whose greatest Lamport is 4
- **THEN** the new step's Lamport is greater than 4, and its text comes before the earlier text at the same place

#### Scenario: A restyle writes only what changed

- **WHEN** a writer makes "ab", plain, bold
- **THEN** the batch holds one style step, bold on, and the text folds as bold "ab"

#### Scenario: Typing after the greatest Lamport value takes it too

- **WHEN** a writer types after reading a step whose Lamport is 18,446,744,073,709,551,615
- **THEN** the new step takes that value, and typing goes on

#### Scenario: A replacement deletes and inserts

- **WHEN** a writer replaces the "a" of "cat" with "u"
- **THEN** the note folds as "cut" in either order of the two batches

#### Scenario: A batch over one write is refused

- **WHEN** a writer types a run of 1,048,576 scalars in one batch and writes it
- **THEN** the batch is due, the write is refused as too large, and the note holds its header alone

#### Scenario: A whole new text becomes one replace

- **WHEN** a note reads "Hello world" and the editor hands over "Hello brave new world", then "Help world"
- **THEN** the first is one insert of "brave new " after the space, nothing deleted, and the note then folds as "Help world"

### Requirement: A whole-text save writes only over the text it started from

A save of a whole new text SHALL name the text the editor started from. A new text of more than 262,144 bytes, what the graph holds of a note, SHALL NOT be saved. Where the note's records no longer fold into the named text, and do not already fold into the new one, the save SHALL write nothing and answer the note as it reads now, so the host can ask the member whether to write over it or save a second note. A note can still fold into more than 262,144 bytes, as two members' edits merged can make it. Notes SHALL hand out its whole text from the records, and SHALL save over it only where the save names all of that text, since an editor that started from less has not seen all of the note.

**Example:** Alice's editor shows "Hello world". Bob's word arrives and the note reads "Hello brave world". Alice saves "Hello world!" from "Hello world": nothing is written, and her host shows her "Hello brave world". If she chooses to write over it, her host saves "Hello world!" from "Hello brave world", and Bob's word is deleted by that save.

#### Scenario: A save over a changed note is refused

- **WHEN** a note changes after an editor read it, and that editor saves a whole new text from what it read
- **THEN** nothing is written, the save answers the note as it reads now, and a save from that text is taken

#### Scenario: A text over the bound is not saved

- **WHEN** an editor saves 262,145 bytes into a note
- **THEN** the save is refused, and nothing is written

#### Scenario: A note longer than the graph holds is not saved from a part of it

- **WHEN** a note folds into 262,145 bytes, and an editor saves a short text from the 262,144 bytes the graph shows
- **THEN** nothing is written, and the note keeps its 262,145 bytes

#### Scenario: A longer note is shortened from all of it

- **WHEN** a note folds into 262,145 bytes, and an editor saves a short text from the whole text notes hand out
- **THEN** the save is taken, and the note reads the short text

### Requirement: Every note the pod holds is reflected into the graph

Notes SHALL write every note the pod holds into notes' zone of the pod's partition of the graph: the note's document as one key, holding one node of the type the host names, with the note's title and its text as the fold reads it, its placer as its author, and the newest time of its header and batches. A key SHALL be written again when what is read of the note changed since it was written: its header, its batches or the count of its malformed operations. A key that no note the pod holds stands for SHALL be removed. A note's text in the graph SHALL be at most 262,144 bytes, whatever its records hold. A reader SHALL read notes from the graph alone. A note created or edited through notes SHALL be caught up before the call returns, so its writer reads it at once.

**Example:** Alice creates the note "Vet" and writes "Monday 10:00" in it. Once the records reach Bob's phone and his notes catch up, Bob reads "Vet", "Monday 10:00", by Alice, from his own graph. He makes it "Monday 10:30", and Alice reads that from hers after her catch-up; the note is still Alice's.

#### Scenario: A note is read by the other member from their own graph

- **WHEN** Alice creates a note and writes in it, and Bob, a member of the pod with a graph of his own, lists his notes before and after his notes catch up, and then edits the note
- **THEN** before, he lists none; after, he reads Alice's title and text; and Alice, after her catch-up, reads Bob's edit, with herself still the note's author

#### Scenario: A note read with one operation in place of another is written again

- **WHEN** the last batch of a note is read as a different batch, their number unchanged, and notes catch up
- **THEN** the note reads by the new batch

#### Scenario: A key no note stands for is removed

- **WHEN** notes' zone holds a key of no note the pod holds, beside a note's, and notes catch up
- **THEN** that key alone is removed
