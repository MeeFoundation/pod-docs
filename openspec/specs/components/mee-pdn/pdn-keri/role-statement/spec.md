# Role statement

## Purpose

The [role statement](../../../../architecture/language/role-statement.md) that every [establishment event](../../../../architecture/language/establishment-event.md) of an identity's [KEL](../../../../architecture/language/kel.md) anchors, which gives each next key its role and each device its [record key](../../../../architecture/language/record-key.md), and the [device id](../../../../architecture/language/device-id.md) derived from it ([ADR-0017](../../../../architecture/adr/0017-keri-identity-layer.md) DR-6, DR-14): its form in bytes, what its reader refuses, and how an event is tied to it.

## Requirements

### Requirement: A role statement is one generic list group with a domain tag, a SAID and an entry for each next key
A role statement SHALL be CESR in the [text domain](../../../../architecture/language/text-domain.md) under genus 2.00: one generic list group, `-J`, or `--J` above 4,095 quadlets, that holds, in this order, the domain tag `Zpdn_role_v1`, the statement's [SAID](../../../../architecture/language/said.md), and one entry for each [next-key digest](../../../../architecture/language/next-key-digest.md) of the event that anchors it, in the order of those digests. The SAID SHALL be a Blake3-256 digest under `E`, taken over the statement's text with the SAID's 44 characters replaced by `#`. An entry SHALL be one of 4: `Xdev` followed by the device's record key, an ML-DSA-65 key under `2AAE`; `Xcos` for the external co-signer; `Xpap` for recovery by paper; `Xsvc` for recovery by the service. The crate SHALL write a statement from its entries in this form, and a statement it wrote SHALL read back as the same entries.

**Example:** the role statement of Alice's rotation 1, whose next keys are phone key 2, the paper and laptop key 1.

```
-JUp                                           generic list group, 1,321 quadlets
Zpdn_role_v1                                   the domain tag
EKUqOzCUWkBbzBzcfzRqa-EwDaF27FFZBiExe6DHda4F   the SAID
Xdev2AAEAJecZjGqO8qS…CkMxSPBGOU                next key 0: a device, the phone's record key, 2,608 characters
Xpap                                           next key 1: recovery by paper
Xdev2AAEAPtUBNCcao-H…6wyHDpFaASqt              next key 2: a device, the laptop's record key, 2,608 characters
```

The statement is 5,288 bytes: 60 for its frame, 2,612 for each device and 4 for each other key. The frame is 64 bytes under `--J`, from 7 devices on.

#### Scenario: A statement of 2 devices and a paper is 5,288 bytes
- **WHEN** the crate writes the statement of 2 devices and recovery by paper
- **THEN** its text is the 5,288 bytes of the example, and its SAID is the Blake3-256 digest of that text with the SAID's 44 characters replaced by `#`

#### Scenario: A written statement reads back
- **WHEN** the crate reads a statement it wrote
- **THEN** it answers with the same entries in the same order, and writes them back to the same bytes

### Requirement: The reader refuses a statement that is not canonical
The crate SHALL refuse, as it reads a role statement: a group under another [count code](../../../../architecture/language/count-code.md); a first element other than `Zpdn_role_v1`; a SAID that is not the digest of the statement's own text; a role tag outside the 4; a device's entry that is not followed by an ML-DSA-65 key under `2AAE`; a key after another role's tag; and a group that ends before its last entry does. It SHALL read no further than the group's end and SHALL say how many bytes the statement took. It SHALL refuse a group larger than the limit its caller names before it reads the group.

**Example:** the statement of Alice's rotation 1, with one change in each row.

| the change | outcome |
|---|---|
| none | read: 2 devices and recovery by paper, 5,288 bytes |
| the tag `Zpdn_role_v2` | refused: no role statement |
| one character of the laptop's record key | refused: the SAID is not the statement's own |
| the phone's record key under `1AAJ`, a P-256 key, the SAID taken over that text | refused: a device's record key is an ML-DSA-65 key |
| `Xfoo` for the paper's entry, the SAID taken over that text | refused: a role outside the 4 |
| a limit of 1,320 quadlets named by the caller | refused before reading: over the limit |

#### Scenario: A changed record key is refused by the SAID
- **WHEN** one character of a record key in a written statement is changed
- **THEN** the crate refuses the statement, since its SAID is no longer its own

#### Scenario: A P-256 record key is refused
- **WHEN** a statement lists a device whose record key is under `1AAJ`, its SAID computed over that text
- **THEN** the crate refuses the statement

#### Scenario: A group over the caller's limit is refused before it is read
- **WHEN** a statement of 1,321 quadlets is read under a limit of 1,320
- **THEN** the crate refuses it as over the limit

#### Scenario: Arbitrary bytes are read or refused
- **WHEN** the reader is given arbitrary bytes
- **THEN** it answers with a statement that writes back to the bytes it took, or with a refusal, and reads nothing past the limit

### Requirement: An establishment event anchors its role statement and nothing else
An establishment event of an identity SHALL anchor exactly one seal, a [digest seal](../../../../architecture/language/digest-seal.md) whose digest is the SAID of the role statement given with the event, and that statement SHALL hold as many entries as the event has next-key digests. The crate SHALL refuse an event with no seal, with a seal of another kind, with a second seal, with a digest seal that holds another digest, and with a statement of another number of entries.

**Example:** Alice's rotation 1, which has 3 next-key digests, given with a role statement.

| the event's seals | the statement given | outcome |
|---|---|---|
| one digest seal, the statement's SAID | 3 entries | passes this rule |
| one digest seal, the statement's SAID | the statement of rotation 2, 4 entries | refused: the seal holds another digest |
| one digest seal over a statement of 2 entries | that statement | refused: 3 next keys and 2 roles |
| the statement's digest seal and a second digest seal | 3 entries | refused: a seal beside the role statement's |

#### Scenario: The seal holds the statement's SAID
- **WHEN** a rotation is given with the role statement whose SAID its one digest seal holds, of as many entries as it has next-key digests
- **THEN** the crate does not refuse it under this rule

#### Scenario: Another statement is refused
- **WHEN** the same rotation is given with a role statement of another SAID
- **THEN** the crate refuses it

#### Scenario: A second seal is refused
- **WHEN** a rotation anchors its role statement's digest seal and one more seal
- **THEN** the crate refuses it

### Requirement: An establishment is read from a stream as a message followed by its role statement
The crate SHALL read one establishment from the start of a text: the event's message with its signatures and [receipts](../../../../architecture/language/receipt.md), as `kerita` reads it, followed by the event's role statement. It SHALL say how many bytes the establishment took, and SHALL write an establishment in the same order. It SHALL read the role statement under the largest size a statement of the event's next keys reaches, 14 quadlets and 653 more for each next-key digest, and SHALL refuse a larger group before it reads it.

**Example:** establishments of Alice's KEL, read under a caller's limit of 4,096 quadlets on a list.

| the establishment | the statement's limit | outcome |
|---|---|---|
| the rotation that lists 32 devices and the paper: 33 next-key digests in 363 quadlets, a statement of 20,911 | 21,563 quadlets | read |
| the inception's message, 2 next-key digests, followed by a statement of 3 devices of 1,973 quadlets | 1,320 quadlets | refused before it is read: over the limit |

#### Scenario: A KEL with its role statements is one stream
- **WHEN** the crate writes an inception and a rotation, each as an establishment, one after the other
- **THEN** it reads the 2 establishments back from that text in order, and the bytes they took add up to the text's length

#### Scenario: A statement is read under the limit its event sets
- **WHEN** a rotation of 32 devices and a paper, with its statement of 20,911 quadlets, is read under a caller's limit of 4,096 quadlets on a list
- **THEN** the crate reads the establishment, and refuses before reading it a statement larger than its event's next keys allow

### Requirement: A device id is derived from the identity's AID and the device's record key
A device id SHALL be the 32 bytes of Blake3 in its key derivation mode, under the context `pdn/device-id/v1`, over the identity's [AID](../../../../architecture/language/aid.md) followed by the device's record key, each as its CESR text. The crate SHALL give the device id of each device a role statement lists, written as a Blake3-256 digest under `E`.

**Example:** the device id of a phone whose record key is `2AAEAJecZjGqO8qS…CkMxSPBGOU`, 2,608 characters.

| the identity's AID | the input | the device id |
|---|---|---|
| `EHuuIxS7ZG31H211XyHDJREVpMGFDNvEtV_p8TFAoQyp`, Alice's | the AID's 44 characters, then the key's 2,608 | `EB2LnmjbZIWuBaao8_6DTjw6mQJLwQOhxgaLlImUMsS-` |
| `ELC0iFt9x953Wt9qSWmn_YnHPvVJtq7LV7olAjtIqm9e`, Mallory's, who lists the same record key | her AID's 44 characters, then the same 2,608 | `EIOd1qjk_pTuzpbroe9tb_Gw6TQ6DdNUOrNzbTlDNgbv` |

#### Scenario: One record key in 2 identities gives 2 device ids
- **WHEN** 2 identities each list a device with the same record key
- **THEN** the 2 device ids differ

#### Scenario: A device id stays across rotations
- **WHEN** a device signs a rotation, so that its key in the key set changes and its record key stays
- **THEN** its device id under the new role statement is the one under the previous statement
