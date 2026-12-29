# Proposal: pdn-witness

## Why

[ADR-0017](../../specs/architecture/adr/0017-keri-identity-layer.md) makes KERI the identity layer, and no device accepts an event of an identity, its inception included, before a majority of the identity's witnesses has receipted it (DR-9, DR-15). [`pdn-keri`](../../specs/components/mee-pdn/pdn-keri/validation/spec.md) holds that rule, and nothing in the workspace gives a receipt, so no identity on KERI can be created outside a test. A stock KERI witness does not qualify. It receipts an event that ADR-0017's validators refuse, and the honest event can then never be receipted at that position (DR-3). And it puts no device's Merkle root into its statements, so they form no stamp (DR-15).

The witness also holds the one guarantee of a KEL that no crate of the workspace gives: of 2 events at one position, at most one is ever accepted. `kerita` and `pdn-keri` are functions that keep nothing between calls, and which of 2 events reached a witness first is a fact that only a witness stores.

The witness is a server, and `kerita` is a library a phone embeds: synchronous, holding no key, keeping no state, touching no network. The witness needs everything that crate leaves out. It is therefore a crate of its own, `pdn-witness`, over `kerita` and `pdn-keri`, and nothing of it enters either.

**Example:** 2 rotations race at position 9 of Alice's KEL, whose witnesses are T1, T2 and T3. Her phone and the co-signer link a tablet, and her laptop and her desktop revoke an old phone.

| step | T1 | T2 | T3 |
|---|---|---|---|
| the linking reaches T1 | receipts the linking | | |
| the revocation reaches T2, since the laptop cannot reach T1 | | receipts the revocation | |
| the linking reaches T2 | | returns the revocation with its receipt, and receipts nothing | |
| the linking reaches T3, with T1's receipt | | | receipts the linking, which is now accepted |
| the linking reaches T1 and T2 again, with the receipts of T1 and T3 | keeps T3's receipt | takes the linking as the event at position 9, without receipting it | |
| rotation 10, which follows the linking | receipts it | receipts it | receipts it |

What each crate decides about the linking:

| | `kerita` | `pdn-keri` | `pdn-witness` |
|---|---|---|---|
| whether it follows Alice's KEL and its signatures verify | decides | | asks `pdn-keri`, which asks `kerita` first |
| its roles, weights, key types, witnesses and size | | decides, before any receipt exists | receipts nothing that fails |
| the revocation at the same position | answers likely duplicitous | passes the answer on | returns the event it receipted first |
| the receipt of the linking | verifies it | attaches it in the form its list takes | signs it |
| state | none | none | the events it holds of Alice's KEL and their receipts, durable, never set back |

## What Changes

A new crate, `crates/pdn-witness`: a library, so that a test runs 3 witnesses in its own process, and a thin process around it, so that a stand and an operator run the same code. ADR-0017 gives the witness more than an identity's first event needs, so the witness is built in 3 parts, each landing before the first step that asks for it. This change builds the first part. The other 2 are changes of their own, described here because the first part's store and its order of requests have to carry them.

| part | what asks for it first |
|---|---|
| receipts | the inception of an identity |
| own fetches, and the exchange between witnesses | the first rotation, which a device signs only after an own fetch made for it has succeeded (DR-16, DR-29) |
| accurate time, and operation outside a stand | the first rule that reads witness time, such as the freshness of a copy of a KEL (DR-15) |

### Part 1: receipts

- **The rules come first.** The witness receipts an event only once it follows the identity's KEL and passes every rule of ADR-0017 that reads no receipt, which `IdentityState::before_receipts` of `pdn-keri` answers.
- **The first event at a position is the only one it receipts.** The same event given again gets the same receipt. Another event at that position gets back the one the witness holds, with every receipt of it that the witness holds. A witness that holds nothing at a position receipts the event there, however late it comes (DR-15).
- **Later events build on an accepted one.** The witness keeps every receipt it is given that verifies, its own and the other witnesses'. An event whose receipts make it accepted becomes the base against which the witness checks the next one, even where the witness receipted a rival of it. The witness then signs nothing for the accepted event, so it never signs 2 receipts at one position. Without this rule, a witness that receipted the losing event of a race could check no later rotation, and would never receipt again.
- **A witness that is behind says where it stands.** Given rotation 10 while it holds events up to 8, it answers with its position and keeps nothing of rotation 10. The device sends the missing events with their receipts.
- **A change of witnesses.** The witness receipts a rotation that adds it, once it has been given the KEL up to that rotation. It receipts a rotation that removes it when it has receipted nothing at that position. It holds no event at a position where the identity's accepted KEL does not list it (DR-16).
- **The receipt comes back on the event.** The witness answers with the event and its receipt attached, as `draft::receipt` of `pdn-keri` attaches it: an indexed signature where the event's witness list holds the witness, a receipt couple where only the previous list does. A section below gives the reason.
- **Durable before it leaves.** The event and the receipt are on disk before the answer is sent. A witness that cannot write, as on a full disk, receipts nothing and answers with an error.
- **One order for each identity.** The witness handles the requests about one identity one at a time, and requests about different identities do not wait for each other. The statements of part 2 rest on this order, since none may give a position below an event the witness has already receipted.
- **One key for good.** The witness's AID is its key, an ML-DSA-65 key under the non-transferable code `2AAD`. Every identity that lists the witness names that key, so the process creates it once and keeps it beside the store.
- **iroh alone** as the transport, over which few networks cut a device off from its witnesses while they let it reach its peers (DR-3). HTTPS comes with part 3.

### Part 2: own fetches, and the exchange between witnesses

- **Key state statements.** A witness answers an own fetch with a statement signed under a domain tag of its own. The statement covers the identity's AID, the latest position the witness has receipted, the digest of the event there, the date, and the Merkle root that the device supplied. A request about a KEL that carries no root gets no answer. No statement gives a position below an event that the witness has receipted, and none is dated earlier than its previous statement for that identity.
- **Events within the same fetch.** The witness gives the device any event that it holds and the device asks for, accepted or not, with every receipt of it that the witness holds.
- **The exchange between witnesses.** A witness that creates or learns a receipt pushes the event and the receipts it holds to each other witness that the event lists and that lacks any of them. A rotation that changes the witnesses goes only to those it keeps. A push is best-effort, since devices pass on what it misses.
- **After its removal** the witness keeps serving the identity's KEL up to the event that removed it (DR-16).
- **Receipts never wait behind statements** (DR-3).

### Part 3: accurate time, and operation outside a stand

- **A date from several time sources**, independent of each other and of the other witnesses' sources. The witness signs no statement while they disagree (DR-3).
- **A request for the time**, which names no identity and carries a random nonce. The witness signs the nonce and its date under a domain tag that only such answers use (DR-31).
- **HTTPS beside iroh**, with the same answers over both (DR-3).
- **A limit on the rate of requests** for each connection, never for each identity, since a flood of requests about one identity would otherwise block its devices' stamps (DR-3).
- **An operator's deployment**: at least 3 witnesses with separate keys, on separate machines, never restored from backups together (DR-3, DR-43).

**Example:** how far Alice gets with each part.

| Alice's act | part 1 | parts 1 and 2 | all 3 |
|---|---|---|---|
| creates her identity on her phone | T1 and T2 receipt the inception, and it is accepted | the same | the same |
| links her laptop | the phone signs no rotation: it has no answer to its own fetch | the phone fetches, signs rotation 1, and it is accepted | the same |
| shares a pod with Bob, whose phone judges whether its copy of her KEL is fresh | no statement to judge by | statements, each dated by one machine's clock | statements dated by 3 witnesses that share no time source |

### The form of a receipt

A witness's answer carries the whole event with the receipt attached to it. A device, a peer and another witness then all hold receipts in the one form in which `pdn-keri` counts them, and `kerita` gains nothing.

**Example:** T1 receipts rotation 13 of Alice's KEL, which moves her from T1, T2 and T3 to A1, A2 and A3, and A1 receipts it too.

| witness | what it sends |
|---|---|
| A1, which rotation 13 lists | rotation 13 with A1's indexed signature at index 0 |
| T1, which only the previous event lists | rotation 13 with a receipt couple of T1's AID and signature |

**Rejected alternatives:**

- An `rct`, a receipt event of its own
  - **Pros:** it is KERI's message for delivering a receipt, and it repeats none of the event's text.
  - **Cons:** `kerita` reads an `rct` and builds none, so it needs a function for that and a vector that keripy reads; the device still moves the signature onto the event before anything counts it.
- A receipt couple from every witness
  - **Cons:** a validator on keripy holds an event back when the witnesses it lists receipted it by couples alone.

## Open Questions

### Whose events a witness receipts

ADR-0017 bounds the size of one KEL and the rate of requests on one connection, and says nothing about how many identities a witness takes on. A modified node can make valid inceptions without end, and each one costs the witness disk for good. That is a denial of service under [defect-reachability](../../specs/code-practices/defect-reachability.md), so an answer is owed before a witness runs outside a stand.

- Every identity whose inception lists the witness, within a bound on the disk. Past the bound, the witness refuses new inceptions and goes on serving the identities that it has. No account and no secret stands between a person and an identity. A flood costs the operator its newcomers until the bound is raised, and never the identities that exist.
- Only an identity that the operator let in, with a token that comes with the inception. A stranger's inception leaves nothing behind. The operator then keeps accounts, and the app needs a way to get a token before the first identity exists, in a part of the design that ADR-0017 defers ("Finding an operator").

**Example:** a modified node sends T1 10,000 inceptions, each with keys of its own and each listing T1, T2 and T3. One inception with its signature and its role statement is about 17,800 bytes.

| option | what T1 stores | Dave, who creates his identity next |
|---|---|---|
| a bound on the disk | about 178,000,000 bytes, or as much of it as the bound leaves room for | gets his receipt, unless the flood has reached the bound |
| a token | nothing | gets his receipt with a token |

### Under which limits a witness reads an event

`kerita` reads an event under limits that its caller gives, and refuses a longer one before it reads it. ADR-0017 allows an identity 32 devices, and it sets no maximum for its witnesses or for its recovery keys. A limit that lets every valid event through is therefore as large as a whole KEL may be, 67,108,864 bytes, and protects the witness from nothing. Under smaller limits that differ, one reader takes a valid event that another refuses.

- A maximum for the witnesses and one for the recovery keys, set in ADR-0017. The limits then follow from the rules, and every witness and every device reads the same events. The 2 numbers have to stand before the first identity of a user, since a maximum set later invalidates the KELs beyond it.
- Limits that each witness's operator configures. It needs no decision, and it serves a stand. Outside one, a rotation can be receipted by some of an identity's witnesses and be unreadable to the others.

**Example:** Alice's identity has 32 devices, and 7 of them sign a rotation, whose current keys take 7 × 652 = 4,564 quadlets.

| option | T1 | T2 |
|---|---|---|
| maximums in ADR-0017 | reads it, as every reader does | reads it |
| each its own, a list of 4,096 quadlets at T1 and of 20,864 at T2 | refuses it unread | receipts it |

## Left to the design

The design of part 1 chooses the store and how a witness is kept from being set back by a restore, the messages a device and a witness exchange, and how the first tests drive the 3 witnesses. The design of part 2 gives a statement its form on the wire. It also settles which event a statement of a witness that lost a race names: ADR-0017 defines the statement by the latest position that the witness has receipted, and at position 9 of the example above T2 receipted the revocation and took the linking as its base.

## Operating conditions

These change what a witness does, and each owes a scenario:

- **A restart.** A witness killed after it wrote a receipt and before it answered gives the same receipt when the event comes again, and still refuses the rival.
- **A full disk.** It receipts nothing, and it goes on returning what it holds.
- **An unstable connection.** A device sends the same event again and gets the same answer. An event that comes before the one it follows leaves nothing behind.
- **A device linking or a membership that moves** reaches the witness only as rotations of a KEL, and a pod never does.
- **Clocks that disagree** change nothing in part 1, which reads no clock. They are what part 3 is for.

Several identities on one node are strangers to each other at a witness: an own fetch names one AID, over a connection with a fresh endpoint key.

## Out of Scope

- **What a device does** — the order in which it sends a rotation to the witnesses, saving the rotation before it is sent and offering it again after a lost race, own fetches and their schedule, stamps, witness time, freshness and the escrow belong to the platform's crates over `pdn-keri`.
- **The rules of a KEL** — ADR-0017's on top of KERI are `pdn-keri`'s, and KERI's are `kerita`'s. The witness applies them and adds none.
- **An operator's other services** — the co-signer, the recovery service and the backup service. A person who wants witnesses of their own runs an operator, with at least 3 of them, and adds none to another operator's (DR-43).

## Capabilities

None is settled. Part 1 adds capabilities under `components/mee-pdn/pdn-witness/`, and its design names them.

## Impact

- **`crates/pdn-witness`** (new), depending on `kerita` and `pdn-keri`, the first crate that calls `pdn-keri` outside its own tests. `kerita`, `pdn-keri` and `pdn-node` stay as they are.
- **The stand:** 3 witnesses beside the nodes, and a container test of the race above.
- **pod-docs:** glossary entries for the key state statement and the own fetch, with part 2.
- **Operations:** from part 3 on, the witnesses an operator runs, and the documentation for running them.
