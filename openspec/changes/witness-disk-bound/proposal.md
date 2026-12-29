# Proposal: witness-disk-bound

## Why

A witness receipts the events of every identity that lists it, and it keeps those events and their receipts for good: it has to know which event it receipted first at a position, and a person who lost every device recovers from the KEL that the witnesses serve. Whoever makes an identity asks nobody. [ADR-0017](../../specs/architecture/adr/0017-keri-identity-layer.md) bounds the size of one KEL (DR-13) and the rate of requests on one connection (DR-3), and says nothing about how many identities a witness takes, or about what it does when its disk runs out. A modified node opens as many connections as it likes, so the rate slows it and stops nothing.

A witness that cannot write receipts nothing. Once the disks of 2 of an identity's 3 witnesses are full, no event of that identity can be accepted, a revocation included.

**Example:** T1, T2 and T3 have 1,000,000,000,000 bytes of disk each, and a modified node makes identities that list all 3 of them. Every event it sends is valid.

| the modified node | each witness stores |
|---|---|
| makes an identity: an inception with its signature and its role statement, about 17,800 bytes | about 31,000 bytes with the 3 receipts |
| rotates that identity to the size limit of a KEL: about 22,600 of the shortest rotations | about 467,000,000 bytes, since the limit leaves signatures and receipts out |
| does the same with 2,200 identities, and sends each witness about 590,000,000,000 bytes, which takes 1 hour and 20 minutes at 1 Gbit/s | its whole disk |
| | Alice's laptop then revokes her stolen phone, no witness receipts the revocation, and her contacts go on sending pod data to the phone |

Under [defect-reachability](../../specs/code-practices/defect-reachability.md) this is reachable over the network by a modified node, and it denies service to honest ones. That obliges a fix before a witness answers anyone outside a stand.

## What Changes

One thing is decided. The rest is under Open Questions, and none of the options there is chosen.

**A witness takes an identity without asking who is behind it.** An identity comes to a witness by its inception, or by a rotation that adds the witness. Every one that passes the rules is taken while there is room, with no account and no secret.

**Rejected alternatives:**

- A token that the operator issues, sent with the inception
  - **Pros:** a stranger's inception leaves nothing on the disk.
  - **Cons:** the operator keeps accounts and ties a person to an AID; the app needs a token before its first identity exists, and ADR-0017 gives it no way to get one.

Whichever options are taken, these hold:

- **What a witness has taken, it keeps.** An identity that was silent for a year is served as any other. Its owner may hold nothing but the paper sheet, and recovers from what the witnesses serve (DR-27).
- **A refusal for lack of room is an answer of its own**, so that the app tells the user that the witnesses take no new identities now, and not that they are out of reach.
- **The operator learns that room runs short** before the witness refuses anyone.

## Open Questions

### How the disk is divided between the identities a witness has and those that come

- A share for each identity. Taking an identity, the witness sets a fixed amount of disk aside for it, and it takes no identity for which no whole share is left. Past its share, an identity grows only into space that no share covers. So nobody takes the room that Alice's revocation needs, whatever they send. A modified node can still shut newcomers out, and at a lower price: 17,800 bytes sent set a whole share aside. The size of the share is the operator's setting. DR-13 estimates a KEL at about 530,000 bytes after 3 years of ordinary use and at about 2,000,000 for a heavy user, and leaves both to be measured.
- One reserve for all. Past a threshold, such as 80% of the disk, the witness takes no new identity, and the rest is for the events of those that it has. It is one comparison, and nothing is set aside for an identity that never rotates. The identities of the modified node are among those that it has, so the reserve is theirs to fill as well, and past that point the witness receipts nothing for anyone.

**Example:** the 2,200 identities above, at a witness that already holds Alice's KEL of 530,000 bytes.

| option | the modified node's identities get | Alice's laptop revokes her stolen phone | Dave creates an identity |
|---|---|---|---|
| a share of 2,000,000 bytes each | their shares, 4,400,000,000 bytes, and all the space that no share covers | receipted: her share has 1,470,000 bytes left | refused until the operator adds disk |
| one reserve, the last 20% | the whole disk, the reserve included | refused | refused |

### Whether anything slows a flood of new identities

With shares, a flood harms newcomers alone, and shares of 2,000,000 bytes on this disk run out after 500,000 inceptions, 8,900,000,000 bytes sent.

- Nothing in the witness. The operator is warned and adds disk. Nothing new is built, and any of the options below can still be added.
- A limit on new identities for each network address and day. The modified node needs many addresses. Honest people share them: a mobile network puts thousands of phones behind one address, and over an iroh relay the witness may see no address of the device at all.
- A limit on new identities for each day, over the whole witness. The disk fills at a known pace, and the operator has weeks to act. The modified node can use up each day's number before honest people come.
- A computation that the device does for its inception, and the witness checks. It costs a person a moment and needs no account. A server computes far faster than a phone, so it delays the flood by an hour or a day. It also adds a field to the message, which a witness cannot demand of apps already released without it.

**Example:** the modified node sends 500,000 inceptions within a day from 1,000 addresses, and Dave creates his identity that evening on a mobile network.

| option | shares taken that day | the disk lasts | Dave |
|---|---|---|---|
| nothing | 500,000 | 1 day | refused until the operator adds disk |
| 10 for each address and day | 10,000 | 50 days | taken, unless 10 people behind his network's address came before him |
| 10,000 for each day | 10,000 | 50 days | refused that day, if the flood came first |
| a computation of 2 seconds on Dave's phone, 0.2 seconds on one core of a server | 500,000, after 52 minutes on 32 cores | 1 day | refused until the operator adds disk |

## Operating conditions

- **A disk that fills** is the subject.
- **A restart.** What is set aside has to follow from what the store holds, so that a witness that restarts takes no identity for which it has no room.
- **An unstable connection.** An inception that comes again belongs to an identity that the witness has, so it gets its receipt and takes no second share.
- **Witnesses with different amounts of room.** T1 refuses Dave's inception for lack of room, T2 and T3 receipt it, and his identity is accepted with no witness to spare. Once T1 has room, it takes the identity like any that comes late.
- **Clocks.** The 2 options that count by the day read the witness's own clock, and a clock that is off moves the hour at which the count starts again. Nothing else here reads one.
- **Several identities on one node** are separate identities at a witness, each with a share of its own. A limit for each address counts them together.
- **A device linking** adds a rotation to a KEL, about 44,000 bytes with its role statement for an identity of 6 devices. **A membership that moves** never reaches a witness.

## Out of Scope

- **The rate of requests**, which a witness limits for each connection (DR-3).
- **The largest number of witnesses and of recovery keys.** ADR-0017 names neither, and every witness listed adds a receipt of 4,416 bytes to each event. The sizes here are those of 3 witnesses.
- **The size limit of a KEL**, which is the same at every reader and not a witness's to lower (DR-13).
- **The disks of an operator's other services.**

## Capabilities

None is settled. The rule on which identities a witness takes, and on what it does without room, belongs with the witness's specs under `components/mee-pdn/pdn-witness/`.

## Impact

- **`crates/pdn-witness`**: the check before an identity is taken, the count of what is set aside, the refusal, and the warning to the operator.
- **ADR-0017**: DR-3 lists what a witness checks before it receipts an event, and gains that a witness may refuse an identity it has no room for.
- **Apps**: the words for a refusal, at the creation of an identity and at a change of operator.
