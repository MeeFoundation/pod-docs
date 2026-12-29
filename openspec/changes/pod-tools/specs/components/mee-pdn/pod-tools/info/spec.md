# Info

> Created by Claude; not proofread yet.

## Purpose

What Info keeps and how readers reach it ([ADR-0023](../../../../architecture/adr/0023-pod-tools-that-apps-share-ship-in-pod-engine.md)). Info keeps claims: each is about a subject, someone or something the pod is about, and carries one value of an ontology type whose shape the value fits. Nothing is modelled as "Ginger has a medication field"; there is a claim, about Ginger, whose value is a `PetMedicationRecord`. Info places each claim as a record of the record store's claim kind, and reflects every claim the pod holds into its zone of the graph through the graph query engine's interface ([ADR-0019](../../../../architecture/adr/0019-pods-read-through-a-graph-query-engine.md)), where readers find them. Which of the ontology's types a claim can carry, and the type a subject takes when its claim names none, are the host's.

## ADDED Requirements

### Requirement: A claim is one record of the claim kind

Info SHALL place each claim as one record of the record store's claim kind, whose payload is a JSON object with exactly these members: `format`, the string `info/1`; `claim_id`; `subject`, an object of exactly `subject_id`, `display_name` and `type_id`; `type_id`, the claim's type; `value`; `at`, milliseconds since 1970 by the writer's clock; and `device`, where the writer names one. Who made a claim SHALL be the member the record is placed under, which the record store sets. A claim record of any other format SHALL be left alone: Info reads nothing into it and reflects nothing of it.

**Example:** Alice's claim that Ginger takes Clavamox, placed under Alice's name:

```json
{"format":"info/1","claim_id":"c-7f3a","subject":{"subject_id":"subject-1b2c3d4e","display_name":"Ginger","type_id":"mee:Subject:v1"},"type_id":"mee:PetMedicationRecord:v1","value":{"medication":[{"brand_name":"Clavamox"}]},"at":1765790000000,"device":"phone"}
```

#### Scenario: A claim of another format is left alone

- **WHEN** a pod holds a claim record `{"at":1761670000000,"key":"site","value":"x"}` and Info catches up
- **THEN** Info's zone holds no claim and no subject

### Requirement: A claim is checked before it is placed

Info SHALL refuse a claim, and place nothing, when its type is not one a claim can carry, when its value does not fit its type's shape by the check the graph query engine makes, or when a claim in the pod already has its id, another member's included, so that an id an unmodified app gives names one claim. A claim made without an id SHALL be given a random one, of 64 random bits.

**Example:** Alice makes a claim about Ginger whose `medication` is a sentence rather than a list of medications. It is refused with the reason, and the pod holds no more records than before.

#### Scenario: A claim that does not fit is refused and nothing is placed

- **WHEN** a member makes a claim whose value does not fit its type, then one whose type is a subject type, then one under the id of a claim already made
- **THEN** each is refused, and the pod holds no record of any of them

### Requirement: Every claim the pod holds is reflected into the graph

Info SHALL write each claim the pod holds into its zone of the pod's partition, under its writer and its id as key (`<member>/<claim id>`) and its id as name, as a node of the claim's type with the claim's value, its writer as author, its time and its device, about its subject. One member's claim SHALL never stand in place of another's: an id names a claim only together with its issuer, and a find by id answers one claim for each member that issued one under it. A claim is not updated, so where one member's records hold one claim id, the first by time and then by record SHALL stand. Info SHALL write each subject into a zone of its own, under the subject's id, labelled and typed as the newest claim about it names it, of the default subject type where that type is no subject type. A key's revision SHALL be the record it stands on, and a key whose revision is unchanged SHALL NOT be written again. A key of a claim or of a subject that no claim record the pod holds stands for SHALL be removed, and a catch-up SHALL keep a claim made while it reads the records. A claim Info makes SHALL be reflected before the call returns, so its writer reads it at once; a claim another member made SHALL be reflected when Info is next materialized for the pod.

**Example:** Alice claims that Ginger takes Clavamox. Once the record reaches Bob's phone and his Info catches up, Bob finds the claim about "ginger" in his own graph, written by Alice. Bob picks that Ginger and claims that Ginger takes Amoxil: the subject then carries 2 claims.

#### Scenario: A claim one member makes is read by the other

- **WHEN** Alice makes a claim about "Ginger", and Bob, a member of the pod with a graph of his own, catches up and then makes a claim on that subject, which he picks
- **THEN** Bob finds Alice's claim about "ginger", written by Alice; his claim is about the same subject; and once Alice catches up, the subject carries 2 claims and a filter on the brand name finds Bob's claim alone

#### Scenario: Of one member's records under one claim id the first stands

- **WHEN** a member places three records under the claim id `c1`, of "Amoxil" at time 2, of "Clavamox" at time 1 and of "Synulox" at time 3, in that order, and Info catches up
- **THEN** that member has the one claim `c1`, of "Clavamox"

#### Scenario: Another member's claim under the same id displaces nothing

- **WHEN** Alice places a claim under the id `c1` at time 2, and Bob places records under `c1` at times 1 and 3, and Alice's Info catches up
- **THEN** a find of `c1` answers two claims, Alice's with Alice's value and Bob's with Bob's

#### Scenario: A subject of no subject type takes the default

- **WHEN** a claim record names its subject's type as `mee:PetMedicationRecord:v1`, and Info catches up
- **THEN** the subject is of the default subject type, `mee:Subject:v1`

#### Scenario: A key no claim record stands for is removed

- **WHEN** Info's two zones each hold a key no claim record stands for, beside a claim and its subject, and Info catches up
- **THEN** each zone holds the claim's or the subject's key alone

#### Scenario: A claim made during a catch-up stays

- **WHEN** Alice claims something about a second subject while her Info's catch-up is reading the records
- **THEN** her graph holds both claims and both subjects after the catch-up

### Requirement: Info's registered version names the host's types

The version Info registers with the graph query engine SHALL name both Info's own version and the types the host gave it, so an app that adds or drops a type registers another version and takes Info's zones over.

**Example:** an app update adds `mee:VetVisit:v1` to the types a claim can carry. Info registers `1.0.0+<digest of the new list>`, the engine reports that `1.0.0+<digest of the old list>` is registered, and the app clears Info's zones and registers again.

#### Scenario: Other types register another version

- **WHEN** Info is registered with a list of types, and then with the same list less one
- **THEN** the second is refused as another version, and once Info's kind is cleared it registers under a version that differs from the first

### Requirement: A claim's value in the graph is bounded

A claim's value in the graph SHALL be at most 65,536 bytes of JSON. A claim record whose value is over that SHALL be left out of the graph and reported.

**Example:** a member's app places a claim record whose value is 100 KB of JSON. Every member's graph holds the pod's other claims, and Info reports that one as left out.

#### Scenario: A claim over the bound is left out

- **WHEN** a pod holds a claim record whose value is over 65,536 bytes, beside one within it, and Info catches up
- **THEN** the graph holds the claim within the bound alone, and the other is reported as left out

### Requirement: A claim is about the subject its writer picked, or one of their own

A claim SHALL be about the subject its writer picked, by its id. A name typed without a pick SHALL give the writer's own subject of that name, and otherwise a new subject with a random id and the name as typed. A subject is the member's whose claim about it is the oldest, by the writer's clock. Another member's subject SHALL be taken only by a pick ([ADR-0021](../../../../architecture/adr/0021-subject-creation-ux.md)).

Names are compared with case and spacing ignored. This is the working choice; taking a name exactly as typed is still open.

**Example:** Alice claims that Ginger takes Clavamox. Bob types "Gin" and picks "Ginger (created by Alice)", so his claim is about her Ginger. Had he typed "Ginger" without picking, it would be about a Ginger of his own. Picking hers once does not make a "Ginger" he types later hers.

#### Scenario: A typed name takes only the writer's own subject

- **WHEN** Alice makes a claim about "Ginger", and Bob, who reads it, takes the subject for "  ginger " typed, claims on it and on Alice's picked one, and takes the subject for "GINGER"
- **THEN** his first name gives a subject other than Alice's, his last gives that subject of his own, and "ginger" still gives Alice hers

### Requirement: Claims are found by a subject's name

Info SHALL find the subject a person names by its id, or by its name with case and spacing ignored, among the subjects the pod's claims are about, whoever named them. Where no name matches, a find SHALL take a subject whose name contains the given one or is contained in it, for a name of 3 characters or more.

**Example:** the pod's claims are about "Ginger the cat". A find about "Ginger" finds its claims.

#### Scenario: A subject is found by its name, or by part of it

- **WHEN** the pod's claims are about "Ginger the cat" and "Pepper", and a person names `s2`, Pepper's id, then "  ginger THE cat", "Ginger", "Gi" and "Saffron"
- **THEN** the first finds Pepper, the next two find Ginger the cat, and the last two find no subject

### Requirement: A form is a type's shape laid out for a person

Info SHALL lay out a type as a form: one input per scalar field, of the kind the field's primitive calls for, a group per nested type, a repeatable row per list, each with whether it is required. A filled form SHALL read back as a value of the type with every blank input dropped, so a field left empty is absent, and the value SHALL then be checked as any claim's is.

**Example:** the form of `PetMedicationRecord` has a repeatable group `medication`. Filled with the active ingredients "Amoxicillin" and a blank, the dose form " tablet " and no end date, it reads back with the one ingredient, the dose form "tablet", and no `end_date`.

#### Scenario: A filled form makes a claim

- **WHEN** a member reads the form of `PetMedicationRecord`, fills it with a blank ingredient, a dose form with spaces around it and no end date, and makes a claim of what it reads back as
- **THEN** the value holds one ingredient, the dose form trimmed and no end date, and the claim is placed
