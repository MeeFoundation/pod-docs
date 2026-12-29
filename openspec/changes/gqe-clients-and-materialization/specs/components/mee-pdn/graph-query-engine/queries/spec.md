## MODIFIED Requirements

### Requirement: A handle reaches only the partitions it was made for

A handle SHALL read no partition but those it was made for, whatever else the graph holds, and SHALL read every client's zone in them. Which partitions a handle is made for is the application's. The application's own handle reads all of them for as long as it lives; a client's handle reads those its client is still granted ([A client's handle is held to its grant](#requirement-a-clients-handle-is-held-to-its-grant)). The same kind, key and name in two partitions SHALL name two nodes, each read only through its own partition.

**Example:** the app gives each pod a partition. "Ginger" (pod-tools `notes` and `meds`) has Alice, Bob and Dan as members; "Travel" (`notes`) has Alice alone. Bob has written the note "vet on Friday" in "Ginger", Dan a medication record for Ginger, and Alice "passport in the top drawer" in "Travel".

| reader | handle on | reads |
|---|---|---|
| Alice in pod "Ginger" | "Ginger" | "vet on Friday" and the medication record |
| Alice in pod "Travel" | "Travel" | "passport in the top drawer" |
| a question across Alice's pods | "Ginger" and "Travel" | all three |
| Dan in pod "Ginger", on his phone | "Ginger" | "vet on Friday" and the medication record, as Alice does |

#### Scenario: A handle on one pod reads that pod alone

- **WHEN** Alice's graph holds the partitions of "Ginger" and "Travel", and she reads in pod "Ginger" through the handle the app gives that pod
- **THEN** every node and subject she reads is in "Ginger"

#### Scenario: A handle across pods reads the partitions it was made for and no other

- **WHEN** Alice's graph holds three partitions, and a question across her pods reads through a handle made for two of them
- **THEN** it reads the nodes of both, each with its partition, and nothing of the third

#### Scenario: A client reads every client's zone in its pod

- **WHEN** the `meds` pod-tool reads in pod "Ginger" through the handle on "Ginger", and the `notes` zone holds "vet on Friday"
- **THEN** it reads the note, though the note is not in its own zone

#### Scenario: Two partitions with the same names keep them apart

- **WHEN** partitions `a` and `b` in one graph hold nodes under the same keys and names
- **THEN** each reads its own nodes and subjects alone, and `b` has no node `claim020` whatever `a` holds

## ADDED Requirements

### Requirement: A client's handle is held to its grant

A `Client` SHALL read through handles held to the partitions it is granted when each query runs. A query that names no partition SHALL read all of them. A client MAY ask for a handle on fewer. A handle on a partition outside the grant, or a query naming one, SHALL fail with a permission error rather than return less. A partition taken back from the grant SHALL be read by no handle already made.

**Example:** Alice grants her assistant five of her ten pods. It asks for medication records and gets those of the five. It asks for "Rio", one of the five, and gets that pod's. It asks for "Taxes", which she did not grant, and gets a permission error.

#### Scenario: A partition outside the grant contributes nothing

- **WHEN** a client granted "Ginger" finds notes, and "Travel" holds notes too
- **THEN** it finds those of "Ginger" alone

#### Scenario: Naming a partition outside the grant fails

- **WHEN** a client granted "Ginger" asks for a handle on "Travel", or looks up a node by key and name in "Travel"
- **THEN** it gets a permission error

#### Scenario: A revocation reaches handles already made

- **WHEN** a client's grant of "Ginger" is revoked after it made a handle on it
- **THEN** the handle's next query fails with a permission error

### Requirement: A client limited to one partition reaches no other

A client SHALL be able to give a `Client` limited to one partition it reaches. The limited `Client` SHALL read, write, remove and announce in that partition alone. A query of it that names no partition SHALL read that partition alone. A query, write or event naming another partition SHALL fail with a permission error, and so SHALL limiting it again to another. Once the partition is taken back from the grant, it SHALL reach none.

**Example:** the calendar is granted "Ginger" and "Travel" and works in "Travel" through a `Client` limited to it. Its query names no pod and returns the notes of "Travel" alone. Its query that names "Ginger" fails.

#### Scenario: A query naming no partition reads the one

- **WHEN** a client granted "Ginger" and "Travel" is limited to "Ginger" and counts notes, naming no partition
- **THEN** it counts those of "Ginger" alone

#### Scenario: A limited client cannot be widened

- **WHEN** a client limited to "Ginger" asks for a handle on "Travel", is limited again to "Travel", or writes into "Travel"
- **THEN** it gets a permission error each time, and "Travel" holds what it held
