# Identity KEL validation

## Purpose

The rules [ADR-0017](../../../../architecture/adr/0017-keri-identity-layer.md) sets over the [establishment events](../../../../architecture/language/establishment-event.md) of an identity's [KEL](../../../../architecture/language/kel.md), which every device and every [witness](../../../../architecture/language/witness.md) applies on top of [kerita](../../kerita/key-state/spec.md)'s validation: the rules that read no [receipt](../../../../architecture/language/receipt.md), the receipts of the previous witnesses, and the order in which an event is refused or waits.

## Requirements

### Requirement: An identity state is a fold of the KEL with its role statements
The crate SHALL fold a KEL, given as its establishments in order, into an identity state: the [key state](../../../../architecture/language/key-state.md) `kerita` reaches after the latest accepted event, that event's [role statement](../../../../architecture/language/role-statement.md), the [record keys](../../../../architecture/language/record-key.md) that rotations dropped, the accepted events' [SAIDs](../../../../architecture/language/said.md), and the bytes the size limit has counted. The crate SHALL need nothing else of the accepted events, so that a node folds a KEL holding one establishment of it in memory at a time. Given a state and the establishment that follows it, or no state and an inception, the crate SHALL answer with the next state or with a verdict, and beside a verdict SHALL hand back the state it was given, unchanged. A fold SHALL go on from any state it is given; the first establishment that is refused or waits SHALL stop it, and the crate SHALL hand back the state it reached beside that verdict. A verdict SHALL be one of `kerita`'s, passed on unchanged, or one of 2 of the crate's: the event waits for receipts of the previous witnesses, or the event is refused under a rule, which the verdict names.

**Example:** Alice's KEL of an inception and 2 rotations, given to Bob's phone one event at a time, then again after a restart.

| given | answer |
|---|---|
| the inception, no state | Alice's identity state at 0 |
| rotation 2, the state at 0 | `kerita`'s verdict: waits for the prior event at sequence number 1 |
| rotation 1, the state at 0 | the state at 1 |
| rotation 2, the state at 1 | the state at 2 |
| the 3 establishments as stored, folded from the start | the same state at 2 |
| the 3 as stored, rotation 2 without its receipts | the state at 1, and the verdict that rotation 2 waits for receipts |
| rotation 2 with its receipts, folded on from that state | the state at 2 |

#### Scenario: A stored KEL folds to the state it was accepted into
- **WHEN** the establishments of a KEL, each accepted in turn, are folded again from the first
- **THEN** the fold reaches the same identity state

#### Scenario: A fold goes on from the state it stopped at
- **WHEN** a KEL is folded whose latest rotation still waits for receipts, and that rotation is folded on from the state handed back once its receipts are in
- **THEN** the first fold hands back the state before that rotation with the verdict that it waits, and the second reaches the state the whole KEL folds to

#### Scenario: A refused establishment leaves the state as it was
- **WHEN** an establishment that breaks a rule is given with a state
- **THEN** the crate hands back that state, unchanged, beside the refusal

#### Scenario: A verdict of kerita is passed on
- **WHEN** a rotation is given before the rotation it follows
- **THEN** the crate answers with `kerita`'s verdict that the event waits for the prior event

### Requirement: An identity's KEL holds an inception and rotations, under the establishment-only trait
The inception of an identity SHALL be an `icp` that sets the [trait](../../../../architecture/language/configuration-trait.md) `EO` once and no other, under an [AID](../../../../architecture/language/aid.md) that is the inception's own SAID, with one current key at weight 1, and every later event SHALL be a `rot`. The crate SHALL refuse a `dip`, a `drt`, an inception without `EO`, one that repeats it, which `kerita` accepts as keripy does, an inception under another AID, and an inception with more than one current key or with a current key at another weight.

**Example:** inceptions of Alice's identity, whose first device is her phone.

| the inception | outcome |
|---|---|
| `icp`, `EO`, phone key 0 at weight 1 | accepted |
| the same without `EO` | refused: no establishment-only trait |
| the same with `EO` twice | refused: the trait stands once |
| the same as a `dip` naming a delegator | refused: a delegated event |
| `icp`, `EO`, phone key 0 and laptop key 0 at 1/2 each | refused: an inception has one current key |
| `icp`, `EO`, an Ed25519 key as the AID and the one current key | refused: an AID that is not the inception's SAID |
| `icp`, `EO`, phone key 0 as the AID | refused by `kerita` as unsupported: an ML-DSA-65 key is no AID |

#### Scenario: An inception with the trait and one key is accepted
- **WHEN** an `icp` sets `EO` and lists one current key at weight 1, and passes every other rule
- **THEN** the crate accepts it

#### Scenario: An inception without the trait is refused
- **WHEN** the same inception sets no trait
- **THEN** the crate refuses it

#### Scenario: An inception that repeats the trait is refused
- **WHEN** the same inception sets `EO` twice
- **THEN** the crate refuses it, where `kerita` accepts it

#### Scenario: An inception under its key as its AID is refused
- **WHEN** an inception names its one current key, an Ed25519 key, as its AID, under the count 1 as its [threshold](../../../../architecture/language/threshold.md), which `kerita` accepts
- **THEN** the crate refuses it

#### Scenario: A delegated rotation is refused
- **WHEN** an event that follows an accepted inception is a `drt`
- **THEN** the crate refuses it, where `kerita` takes a `drt` of an AID nothing delegates as a rotation

### Requirement: Thresholds are one clause of fractional weights, and a next key carries the weight of its role
The threshold of an establishment event's current keys and that of its next keys SHALL each be one clause of fractional weights. Each next key SHALL carry the weight of the role the event's role statement gives it: 1 for recovery by paper and for recovery by the service; 1/2 for the external co-signer; and for a device 1/2, or 1 where the statement lists that device alone and no external co-signer. A role statement SHALL list at most one external co-signer. The crate SHALL refuse an event that breaks any of these.

**Example:** the next keys of Alice's events, and the same with one weight changed.

| next keys and weights | outcome |
|---|---|
| phone at 1, paper at 1: a sole device, no external co-signer | accepted |
| phone at 1/2, laptop at 1/2, paper at 1 | accepted |
| phone at 1/2, external co-signer at 1/2, paper at 1 | accepted |
| phone at 1/2, paper at 1: a sole device at 1/2 | refused: a weight other than its role's |
| phone at 1/2, laptop at 1/2, paper at 1/2 | refused: a weight other than its role's |
| phone at 1, external co-signer at 1/2 | refused: a weight other than its role's |
| the threshold of the next keys the count `2` | refused: no single clause of fractional weights |
| 2 entries of the external co-signer | refused: more than one external co-signer |

#### Scenario: A sole device without an external co-signer carries 1
- **WHEN** an event's role statement lists one device and no external co-signer, and commits to that device's key at weight 1
- **THEN** the crate does not refuse it under this rule

#### Scenario: A sole device at 1/2 is refused
- **WHEN** the same event commits to that device's key at 1/2
- **THEN** the crate refuses it

#### Scenario: A sole device beside the external co-signer at 1 is refused
- **WHEN** an event's role statement lists one device and the external co-signer, and commits to the device's key at weight 1
- **THEN** the crate refuses it, and a rotation that the device's key alone signs is not drafted

#### Scenario: A recovery key below 1 is refused
- **WHEN** a rotation commits to the paper's key at 1/2
- **THEN** the crate refuses it

#### Scenario: A threshold given as a count is refused
- **WHEN** a rotation's threshold of current keys is the count `2`
- **THEN** the crate refuses it, where `kerita` accepts it

#### Scenario: A threshold of 2 clauses is refused
- **WHEN** a rotation's threshold of next keys is 2 clauses of fractional weights
- **THEN** the crate refuses it, where `kerita` accepts it

### Requirement: The current keys of a rotation are its signers, at the weights committed for them
Every current key of a rotation SHALL sign the rotation and SHALL expose a [next-key digest](../../../../architecture/language/next-key-digest.md) of the previous establishment event, and its weight in the rotation SHALL be the weight that event committed at that digest. A rotation that lacks the signature of one of its current keys SHALL wait for signatures, and a signature that exposes no digest SHALL count as no signature of a key under a commitment of the previous event. The crate SHALL refuse a rotation with a current key under no commitment of the previous event, whether or not that key has signed, since no signature would make it acceptable, and with a current key at another weight than its commitment's.

A current key SHALL stand in the event once, and the crate SHALL refuse a rotation that lists one again, whether or not every copy has signed. A copy adds no weight, since `kerita` counts each digest a signature exposes once, and it brings one more signature to verify over a longer text: without the rule, one key listed 1,000 times is accepted after 1,000 checks. With it, a rotation lists no more current keys than the previous event has next-key digests.

**Example:** rotation 2 of Alice's KEL, where rotation 1 committed phone key 2 and laptop key 1 at 1/2 each and the paper at 1.

| current keys of rotation 2 | signed by | outcome |
|---|---|---|
| phone key 2 and laptop key 1 at 1/2 each | both | accepted |
| the paper's key at 1 | the paper | accepted: a recovery rotation |
| phone key 2 and laptop key 1 at 1/2 each | the phone alone | `kerita`'s verdict: waits for signatures |
| phone key 2 at 1 | the phone | refused: another weight than its commitment's |
| phone key 2, laptop key 1 and phone key 2 again, at 1/2 each | both, the phone twice | refused: a current key listed twice |
| phone key 2, laptop key 1 and a key no commitment holds | all 3 | refused: a current key under no commitment |
| phone key 2, laptop key 1 and a key no commitment holds | the phone and the laptop | refused: a current key under no commitment |

Rotation 3 lists the phone's, the laptop's and the tablet's keys. Signed by the phone and the laptop alone, it waits for signatures, though the 2 meet both thresholds. Signed by all 3, with the tablet's signature under the current-only code, which exposes no digest, it waits for signatures too, and with that signature exposing the tablet's digest it is accepted.

#### Scenario: Two devices sign at their committed weights
- **WHEN** a rotation lists as current keys 2 devices' keys, each at the 1/2 the previous event committed, and both sign
- **THEN** the crate does not refuse it under this rule

#### Scenario: A current key at another weight is refused
- **WHEN** a rotation lists at weight 1 a key the previous event committed at 1/2
- **THEN** the crate refuses it

#### Scenario: A current key listed twice is refused
- **WHEN** a rotation lists a device's key twice beside another device's, or the paper's key twice, and every copy has signed
- **THEN** the crate refuses it, where `kerita` accepts it, and accepts the same rotation with each key once

#### Scenario: A current key under no commitment is refused
- **WHEN** a rotation lists a current key whose digest the previous event does not hold, signed by signers that meet both thresholds, once with that key's own signature and once without it
- **THEN** the crate refuses both, where `kerita` accepts them

#### Scenario: A current key that has not signed leaves the rotation waiting
- **WHEN** a rotation's 3 current keys are each under a commitment, and it carries the signatures of 2 of them, which meet both thresholds
- **THEN** the crate answers that it waits for signatures, where `kerita` accepts it

#### Scenario: A committed key's signature that exposes nothing counts as none
- **WHEN** a rotation's 3 current keys are each under a commitment, the signatures of 2 of them meet both thresholds, and the third key's signature exposes no digest
- **THEN** the crate answers, under the rules before receipts and under every rule, that it waits for signatures, and accepts the rotation once that signature exposes its key's digest

### Requirement: A next-key digest stands in one entry
The next-key digests of an establishment event SHALL all differ, whatever roles their entries have. The crate SHALL refuse an event that lists one digest twice, an inception as much as a rotation. One key behind 2 digests would sign the next rotation at both and carry the weight of both, so that one party reaches alone the threshold that takes 2; and a digest under 2 roles has no one role for the rules to read.

**Example:** rotation 2 of Alice's KEL, signed by her phone and her laptop, which links her tablet.

| the next-key digests | outcome |
|---|---|
| the phone's, the paper's, the laptop's and the tablet's, all different | accepted |
| the phone's new digest in the tablet's entry too | refused: a next-key digest listed twice; accepted, it would let the phone rotate alone, at 1/2 for each entry |
| one digest as the external co-signer's and as the recovery service's | refused: a next-key digest listed twice |

#### Scenario: Different digests are accepted
- **WHEN** an inception or a rotation lists next-key digests that all differ
- **THEN** the crate does not refuse it under this rule

#### Scenario: One digest in 2 devices' entries is refused
- **WHEN** a rotation that links a device lists a signer's new digest in that device's entry too
- **THEN** the crate refuses it, where `kerita` accepts it, and does not draft it

#### Scenario: One digest under 2 roles is refused
- **WHEN** a rotation lists one digest as the external co-signer's and as the recovery service's, or an inception lists its device's digest as the paper's
- **THEN** the crate refuses it, where `kerita` accepts it

### Requirement: A next key that is carried forward keeps its role
A next-key digest that an establishment event shares with the previous establishment event SHALL have, in the event's role statement, the role the previous statement gave it. The crate SHALL refuse an event that gives such a digest another role.

**Example:** rotation 2 of Alice's KEL carries the paper's digest forward from rotation 1.

| the role of the paper's digest in rotation 2 | outcome |
|---|---|
| recovery by paper | accepted |
| a device, with a record key | refused: a role changed |
| recovery by the service | refused: a role changed |

#### Scenario: A carried recovery key stays a recovery key
- **WHEN** a rotation carries the paper's digest forward under recovery by paper
- **THEN** the crate does not refuse it under this rule

#### Scenario: A relabelled key is refused
- **WHEN** a rotation carries a device's digest forward under recovery by paper
- **THEN** the crate refuses it

### Requirement: A device that stays and does not sign keeps its next-key digest
Where an establishment event's role statement lists a record key that the previous statement also listed, and none of the event's current keys is the key behind that device's previous next-key digest, the event SHALL commit to the same digest for that record key. The crate SHALL refuse an event that commits to another one. The entries may stand in another order: the rule reads each device by its record key. A device therefore gets another next key in 2 ways alone: it signs the rotation, or it is revoked and linked again under a new record key, and a second party reads both acts in the changes of the rotation.

Without the rule, one device under malware takes the identity through a second party that does not see the change: 2 signers would move a third device's place in the key set to a key of the attacker's, who then holds the weight of 2 devices.

**Example:** rotation 3 of Alice's KEL, whose rotation 2 committed to keys of her phone, her laptop and her tablet at 1/2 each, and to her paper's at 1.

| rotation 3 | signed by | outcome |
|---|---|---|
| the tablet's digest as in rotation 2 | the phone and the laptop | accepted |
| the same entries in another order | the phone and the laptop | accepted |
| the digest of Mallory's key under the tablet's record key | the phone and the laptop | refused: another next key for a device that stays and does not sign |
| a new digest under the tablet's record key | the phone and the tablet | accepted: the tablet signs |
| the tablet revoked and a watch linked | the phone and the laptop | accepted |
| the phone's and the laptop's digests swapped | the paper | refused: another next key for a device that stays and does not sign |

#### Scenario: A device that did not sign keeps its digest
- **WHEN** a rotation signed by 2 of 3 devices holds the third device's digest as the previous event committed it
- **THEN** the crate does not refuse it under this rule, in whatever order the entries stand

#### Scenario: Another next key for a device that did not sign is refused
- **WHEN** the same rotation holds another digest under the third device's record key
- **THEN** the crate refuses it, where `kerita` accepts it

#### Scenario: A device that signs commits to a new key
- **WHEN** the third device is one of the rotation's signers and its digest is replaced
- **THEN** the crate accepts the rotation

#### Scenario: A recovery rotation moves no device's commitment
- **WHEN** a rotation that the paper signs alone keeps 2 devices and swaps their digests
- **THEN** the crate refuses it, and accepts the rotation that leaves both digests in place

### Requirement: A role statement lists at most 32 devices, and no record key twice or again
A role statement SHALL list at most 32 devices and SHALL list no record key in 2 entries. A record key that an earlier role statement of the KEL listed and a later one left out SHALL be listed by no statement after that. The crate SHALL refuse an event whose statement breaks any of these.

**Example:** role statements of Alice's KEL, whose rotation 5 revoked her old phone.

| the statement | outcome |
|---|---|
| 32 devices | accepted |
| 33 devices | refused: more than 32 devices |
| the laptop's record key in 2 entries | refused: a record key listed twice |
| the old phone's record key, in rotation 6 | refused: a record key that a rotation dropped |
| the old phone's record key, in rotation 7, after a rotation 6 that leaves it out | refused: a record key that a rotation dropped |

#### Scenario: A 33rd device is refused
- **WHEN** a rotation's role statement lists 33 devices, where the same rotation with 32 passes
- **THEN** the crate refuses it

#### Scenario: A record key in 2 entries is refused
- **WHEN** a role statement lists one record key in 2 entries
- **THEN** the crate refuses the event

#### Scenario: A dropped record key is refused for good
- **WHEN** a rotation drops a device, and a later rotation lists that device's record key
- **THEN** the crate refuses the later rotation, and a fold of the stored KEL refuses it too

### Requirement: Every current key is an ML-DSA-65 key
Every current key of an establishment event SHALL be an ML-DSA-65 key (FIPS 204) under `2AAE`, whatever role the digest it exposes has: a device, the external co-signer, recovery by paper or by the service. A device's record key is one by the role statement's form. The crate SHALL refuse an event that carries a current key of another type. A next key's type shows only when a rotation exposes it: until then the event holds its digest alone, so a digest of a key of another type is accepted, and the rotation that exposes it is refused. The rule reads a key's type: where the key is held is no part of an event.

**Example:** rotation 2 of Alice's KEL, signed by her phone and her laptop.

| the keys | outcome |
|---|---|
| phone key 2 and laptop key 1, both ML-DSA-65 | accepted |
| laptop key 1 a P-256 key, committed by its digest in rotation 1 | refused: a current key of another type |
| in the laptop's place, a co-signer's P-256 key or the recovery service's Ed25519 key, committed in rotation 1 | refused: a current key of another type |
| the inception's current key a P-256 key | refused: a current key of another type |

#### Scenario: A P-256 inception key is refused
- **WHEN** an inception lists a P-256 key as its one current key, signed by that key
- **THEN** the crate refuses it, where the same inception under an ML-DSA-65 key is accepted

#### Scenario: A P-256 key in a device's slot is refused
- **WHEN** a rotation's signer exposes a device's digest with a P-256 key that matches the digest
- **THEN** the crate refuses the rotation, where `kerita` accepts it

#### Scenario: A recovery key or a co-signer's key of another type is refused
- **WHEN** a rotation is signed by an Ed25519 key that matches the recovery service's digest, or by a P-256 key that matches the co-signer's
- **THEN** the crate refuses the rotation, where `kerita` accepts it, and accepts the same rotation under an ML-DSA-65 key

### Requirement: An event lists an odd number of witnesses, at least 3, under non-transferable ML-DSA-65 keys, with a majority as its threshold
The witness list an establishment event sets SHALL hold an odd number of witnesses, at least 3, each under a [non-transferable](../../../../architecture/language/non-transferable.md) ML-DSA-65 key, `2AAD`, and the event's witness threshold SHALL be a majority of that list: the smallest count above half. The crate SHALL refuse an event that breaks any of these. An even number tolerates no more failures than one witness fewer, and it lets 2 rotations that race split the witnesses in halves: of 4 witnesses under threshold 3, each rotation collects 2 receipts and neither completes.

**Example:** establishment events of Alice's KEL.

| the list the event sets | witness threshold | outcome |
|---|---|---|
| 3 witnesses under `2AAD` | 2 | accepted |
| 5 witnesses under `2AAD` | 3 | accepted |
| 3 witnesses under `2AAD` | 3 | refused: a threshold other than a majority |
| 3 witnesses under `2AAD` | 1 | refused: a threshold other than a majority |
| 2 witnesses under `2AAD` | 2 | refused: fewer than 3 witnesses |
| 4 witnesses under `2AAD` | 3 | refused: an even number of witnesses |
| 2 witnesses under `2AAD` and an Ed25519 one under `B`, or a P-256 one under `1AAI` | 2 | refused: a witness under another code |
| 2 witnesses under `2AAD` and one under `2AAE`, the transferable code | 2 | refused: a witness under another code |

#### Scenario: Three witnesses with threshold 2 are accepted
- **WHEN** an event sets a list of 3 witnesses under `2AAD` with witness threshold 2
- **THEN** the crate does not refuse it under this rule

#### Scenario: A witness under a key of another type is refused
- **WHEN** a rotation cuts 1 of 3 witnesses and adds an Ed25519 witness under `B` or a P-256 witness under `1AAI`, with witness threshold 2
- **THEN** the crate refuses it, where `kerita` accepts it

#### Scenario: A rotation that cuts to 2 witnesses is refused
- **WHEN** a rotation cuts 1 of 3 witnesses and adds none
- **THEN** the crate refuses it

#### Scenario: An even number of witnesses is refused
- **WHEN** a rotation adds a fourth witness to 3 and cuts none, with witness threshold 3, or an inception is drafted with 4 witnesses
- **THEN** the crate refuses the rotation, where `kerita` accepts it, and does not draft the inception

#### Scenario: A threshold of every witness is refused
- **WHEN** an event sets a list of 3 witnesses with witness threshold 3
- **THEN** the crate refuses it

#### Scenario: A witness under a transferable code is refused
- **WHEN** a rotation adds a witness whose prefix is an ML-DSA-65 key under `2AAE`
- **THEN** the crate refuses it, where `kerita` accepts it

### Requirement: A KEL with its role statements stays within 67,108,864 bytes
The texts of a KEL's events, as their signatures cover them, and the texts of the role statements those events anchor SHALL sum to at most 67,108,864 bytes. Signatures and receipts SHALL stay outside the sum. The crate SHALL refuse the event that takes the sum past the limit, and the answer SHALL be the same whichever signatures and receipts the event's message carries.

The value is a starting point to develop and test against, not the result of a measurement: a preliminary estimate for ML-DSA-65 keys came to a little over 50 MB, and 67,108,864 bytes, 64 MiB, is a round number above it (ADR-0017, DR-13). It moves down if it proves too large and up if it proves too small. Signatures and receipts stay outside the sum because 2 devices can hold different receipts of the same events and would otherwise answer differently about one KEL. A KEL at the limit therefore takes more storage than the limit: about 203 MB for ordinary rotations of 2 devices under 3 witnesses. The number of events has no limit of its own, since the size bounds it: the shortest rotation, signed by a paper alone, takes 2,964 bytes with its role statement, so about 22,600 of them fit.

The limit bounds the length of a KEL and not the work of checking one. Every key and every witness signs the whole text of an event, so an event's check costs the number of signatures and receipts verified times the event's length. No rule bounds how many recovery keys and witnesses an event lists. Until one does, that work is bounded only by the limits the caller sets on what it reads.

**Example:** a rotation of 5,608 bytes with a role statement of 5,288 bytes, 10,896 in sum, after KELs of 2 lengths.

| the KEL before it | the rotation's message | the sum | outcome |
|---|---|---|---|
| 67,097,968 bytes | with 2 receipts | 67,108,864 | accepted |
| 67,097,968 bytes | with 3 receipts | 67,108,864 | accepted: receipts are outside the sum |
| 67,097,972 bytes | with 2 receipts | 67,108,868 | refused: over the size limit |

#### Scenario: A KEL at the limit is accepted
- **WHEN** a rotation brings the sum to exactly 67,108,864 bytes
- **THEN** the crate does not refuse it under this rule

#### Scenario: A KEL past the limit is refused
- **WHEN** a rotation takes the sum past 67,108,864 bytes
- **THEN** the crate refuses it, as it validates the rotation and as it drafts one

#### Scenario: Receipts do not move the sum
- **WHEN** one rotation is given once with 2 receipts and once with 3
- **THEN** the sum after it is the same both times

### Requirement: A rotation needs receipts from a majority of the previous witnesses
A rotation SHALL be accepted only once the witnesses whose receipts it carries include a majority of the witnesses the previous establishment event lists, beside the receipts `kerita` counts against the list the rotation sets. A witness SHALL count by an [indexed signature](../../../../architecture/language/indexed-signature.md) that verifies into the list the rotation sets, or by a receipt couple attached to the rotation whose AID one of the 2 lists holds and whose signature verifies under that AID; it SHALL count once, whichever forms its receipt comes in. A couple under an AID that neither list holds SHALL count for nothing and SHALL not be verified. A rotation short of that majority SHALL get the verdict that it waits for receipts of the previous witnesses. An inception has no previous list.

**Example:** rotation 13 of Alice's KEL moves her from Tellipod's witnesses T1, T2 and T3 to her company's A1, A2 and A3, with witness threshold 2.

| receipts attached to rotation 13 | `kerita` | the crate |
|---|---|---|
| A1's and A2's indexed signatures, T1's and T2's couples | accepted | accepted: 2 of T1, T2 and T3, and 2 of A1, A2 and A3 |
| the same, with T3's couple in place of T2's | accepted | accepted |
| A1's, A2's and A3's indexed signatures alone | accepted | waits for receipts of the previous witnesses |
| A1's and A2's indexed signatures, T1's couple | accepted | waits for receipts of the previous witnesses |
| the first row, with T2's couple signed by another key | accepted | waits for receipts of the previous witnesses |
| A1's indexed signature, T1's and T2's couples | waits for receipts | `kerita`'s verdict, passed on |

A rotation that replaces T3 alone with T4 needs no couple: T1's and T2's indexed signatures are a majority of both lists. With T1's and T4's indexed signatures and one under T2's index that another key made, `kerita` passes over the third and accepts the rotation on the first 2, and the crate counts T1 alone of the previous list: the rotation waits for receipts of the previous witnesses.

#### Scenario: Couples of 2 removed witnesses complete the previous majority
- **WHEN** a rotation that replaces all 3 witnesses carries 2 indexed signatures of the new witnesses and the couples of 2 of the previous witnesses
- **THEN** the crate accepts it

#### Scenario: The new witnesses alone leave the rotation waiting
- **WHEN** the same rotation carries the indexed signatures of all 3 new witnesses and no couple
- **THEN** the crate answers that it waits for receipts of the previous witnesses, where `kerita` accepts it

#### Scenario: A couple that does not verify counts for nothing
- **WHEN** the rotation carries one previous witness's couple and a second couple under a previous witness's AID with another key's signature
- **THEN** the crate answers that it waits for receipts of the previous witnesses

#### Scenario: A witness that stays counts toward both lists
- **WHEN** a rotation replaces 1 of 3 witnesses and carries the indexed signatures of the 2 that stay
- **THEN** the crate accepts it with no couple attached

#### Scenario: An indexed signature that does not verify counts for nothing
- **WHEN** a rotation replaces 1 of 3 witnesses and carries the indexed signatures of one witness that stays and of the one added, and an indexed signature at the other stayer's index that another key made
- **THEN** the crate answers that it waits for receipts of the previous witnesses, where `kerita` accepts it

#### Scenario: One witness under 2 forms counts once
- **WHEN** a rotation that replaces all 3 witnesses carries one previous witness's couple twice and no other previous witness's receipt
- **THEN** the crate answers that it waits for receipts of the previous witnesses

### Requirement: The rules before receipts are answered apart, and a broken rule is refused before any wait
The crate SHALL answer 2 questions about an establishment. The first SHALL apply every rule of this spec and of the role statement's that reads no receipt, and SHALL answer with the key state the event reaches once receipted; a witness asks it before it receipts an event. The second SHALL apply the receipt rules too. Under either, an event that breaks a rule SHALL be refused whatever receipts it lacks, so that no caller keeps it waiting.

The crate SHALL ask `kerita` first for the event's place in the KEL, and pass on its verdict when the event does not follow the state it is given with. It SHALL then apply every rule that reads no signature, which is every rule but the one on the weight a rotation's signer was committed at, and only then have the signatures verified. An event that breaks one of those rules SHALL be refused whatever signatures it lacks, and its refusal costs no signature check, however many keys, witnesses and signatures it lists.

**Example:** rotations of Alice's KEL, given with no receipt attached.

| rotation 2 | the rules before receipts | every rule |
|---|---|---|
| links a tablet | Alice's key state at 2 | `kerita`'s verdict: waits for receipts |
| the same, with the paper committed at 1/2 | refused: a weight other than its role's | refused: a weight other than its role's |
| the same, signed by the phone alone | `kerita`'s verdict: waits for signatures | `kerita`'s verdict: waits for signatures |
| the paper committed at 1/2, signed by nobody | refused: a weight other than its role's | refused: a weight other than its role's |
| rotation 1 again, once rotation 2 is accepted | `kerita`'s verdict: a duplicate | `kerita`'s verdict: a duplicate |

#### Scenario: A witness is answered without receipts
- **WHEN** a rotation that passes every rule is given with no receipt, under the rules before receipts
- **THEN** the crate answers with the key state the rotation reaches

#### Scenario: A rule-breaking rotation without receipts is refused, not held
- **WHEN** a rotation that lowers the paper's weight is given with no receipt, under every rule
- **THEN** the crate refuses it under the rule on weights, and does not answer that it waits for receipts

#### Scenario: A rule-breaking rotation is refused before its signatures are read
- **WHEN** a rotation that lowers the paper's weight is given with no signature, and again with one signature that does not verify
- **THEN** the crate refuses both under the rule on weights, where the rotation that keeps the rules, given the same way, gets `kerita`'s refusal of an event that no key signed

#### Scenario: An event at a taken position gets kerita's verdict
- **WHEN** rotation 1 is given again after rotation 2, and then a rival of rotation 1 whose current key no commitment holds
- **THEN** the crate answers with `kerita`'s verdicts, a duplicate and a likely duplicitous event, and refuses under the rule on commitments the same rival made to follow rotation 2
