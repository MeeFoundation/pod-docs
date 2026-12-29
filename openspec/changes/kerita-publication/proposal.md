# Proposal: kerita-publication

## Why

[`kerita`](../../specs/components/mee-pdn/kerita/crate/spec.md) and [`kerita-cesr`](../../specs/components/mee-pdn/kerita-cesr/crate/spec.md) are usable on their own, outside the platform, and publishing them as a standalone implementation of a KERI subset is likely once the work on them is done. Today both say `publish = false`, and their only caller is `pdn-keri`, in the same workspace: a change of their public API that breaks it is fixed in the same pull request. A caller outside the workspace has none of that. It meets a change of the API at its next upgrade, it reads the README and the rustdoc instead of the spec tree, and it learns what a changed answer means from the compiler or not at all.

Three things such a caller needs are written nowhere. The first is which changes of the public API a release may make without breaking its callers. The second is where a caller starts: neither README shows a use of the crate, `Limits` says what each of its 3 numbers bounds and gives none, and the rules a caller must keep stand in the rustdoc of the types they concern. The third is what the package says about itself: no `rust-version`, no `repository`, and no word on which commit of keripy the crate is held to.

**Example:** a wallet outside the workspace depends on `kerita` and matches on `Verdict`, and a later release answers a rival rotation that recovers a stolen key with a verdict of its own, which the crate does not hold today.

| the wallet's code | what the upgrade does |
|---|---|
| one arm per verdict | the build fails, and the wallet's author decides what the new verdict means |
| the verdicts it knows and `_ => keep it and try again` | the build passes, and the wallet keeps for good an event that nothing it receives makes acceptable |

## What Changes

Nothing is decided. The change settles what the 2 crates promise to a caller outside the workspace, writes it into their specs, brings the public API to it, and then turns `publish = false` off. The questions stand under Open Questions, strongest option first. Until then the public API changes freely.

## Open Questions

### What a new variant of a public enum does to its callers

- `Verdict` stays exhaustive, and a new verdict raises the major version; so do `Ilk`, `Seal`, `Threshold` and `Validator`, which a caller matches on to decide something. A verdict says what to do with an event, and a caller that has not decided it for a new one has no safe default: to accept is wrong, and so is to wait for good.
- Every public enum is `#[non_exhaustive]`: a new variant is a minor release, and each caller carries a wildcard arm written before the variant existed.

**Example:** the verdict of the case in Why, added in a release.

| option | the release | a caller with one arm per verdict |
|---|---|---|
| exhaustive | major | keeps the old release until its author writes the new arm |
| `#[non_exhaustive]` | minor | cannot be written: the compiler asks for a wildcard arm, which takes the new verdict silently |

### What a new field of a public struct does to its callers

- A constructor or a `Default` for each struct a caller fills, and `#[non_exhaustive]` on it: `Limits`, `Draft`, `Context`. The structs a caller only reads, `Slot`, `SourceSeal`, `Group` and `GenusVersion`, take `#[non_exhaustive]` alone.
- The fields stay public with nothing beside them, and a new field raises the major version.

**Example:** `Limits`, whose fields are `body`, `list` and `attachments`, gains a fourth, the number of signatures one message may carry.

| option | a caller that wrote `Limits { body, list, attachments }` |
|---|---|
| a constructor | writes `Limits::new(body, list, attachments)`, and the new field takes the value that bounds nothing new |
| public fields alone | does not compile after the upgrade |

### Whose type a refusal is

- Each crate's own: `kerita-cesr` answers `Unsupported` and `Malformed`, the only 2 it raises, and `kerita` has a type with `OverLimit` and `Invalid` as well and a `From` for the first. A new category in `kerita` then leaves the API of `kerita-cesr` as it is. The cost is a move of about 135 mentions in `kerita` and `pdn-keri`, and a caller of the primitives `kerita` re-exports sees the type of `kerita-cesr` there.
- One type for both, `kerita-cesr`'s, with a sentence in its doc on which categories `kerita-cesr` raises. A caller of `kerita` matches on one type; a caller of `kerita-cesr` alone has 2 arms no input reaches.

**Example:** a caller of `kerita-cesr` alone reads a P-256 key cut short, `1AAJAzab`.

| option | what it gets | the arms its match needs |
|---|---|---|
| each crate's own | `Malformed` | `Unsupported`, `Malformed` |
| one type | `Malformed` | those 2, and `OverLimit` and `Invalid`, which `kerita-cesr` never answers |

The reasons inside a refusal are text for a person to read, in both options. No caller reads them: `pdn-keri` decides on key state, slots and seals.

### What limits a caller starts from

- The rule for choosing them, in the doc of `Limits`, with one computation: how many quadlets a key, a digest and a signature take, and so what a KEL of the caller's own largest event needs. The caller knows its largest event, and the crate does not.
- A constant of the crate, or a `Default`. A caller starts with nothing to compute; the numbers then have to be chosen for every use of KERI at once, and a caller whose events outgrow them learns it from a refusal.

**Example:** a caller whose largest event lists 32 ML-DSA-65 keys of 2,608 characters, 652 quadlets, each.

| option | the limit on a list |
|---|---|
| the rule | 32 × 652 = 20,864 quadlets, as its author computes from the doc |
| a constant | whatever the crate says: at the 2,048 of the crate's own tests the event is refused |

### What Rust the crates ask for

- The lowest version that builds them, in `rust-version`, held by a job that builds both with it. The crates of today's product build ask for 1.88 at most.
- The version `rust-toolchain.toml` pins, 1.99.1, with no job of its own: every bump of the workspace's compiler then raises what a caller outside must have.

## What a release carries besides

None of these holds a choice, and each is done before the first release.

- **A use of the crate in the README of `kerita`**, compiled as a test: an inception read, folded and followed by a rotation, with the bytes a caller signs and the `Validator` it names. The default, `Remote`, is the safe one, and the example says when the other 2 apply.
- **What the crate is held to**, in the README: the commit of `crates/kerita/oracle/KERIPY_PIN` and the Rust version.
- **The metadata of the package:** `rust-version`, `repository`, `readme`, `keywords`, `categories`, and a version beside the path of `kerita-cesr` in `kerita`'s manifest, without which `cargo publish` refuses it.
- **Docs that read without the repository.** The sources point at the spec tree of the platform and at ADR-0017, which a reader of docs.rs does not have; a public item's doc states its contract itself, and `private_intra_doc_links`, which the workspace allows because nothing is published, is denied for these 2 crates.
- **What is public by accident.** `kerita::fuzz` is public for the fuzz targets and hidden from the docs; it leaves the published surface or stands behind a feature.
- **What the package holds.** The corpora take most of both packages, about 2,000,000 bytes in `kerita` and 1,600,000 in `kerita-cesr`, and without them the tests of a published package do not run.

## Operating conditions

None of them changes the outcome: the change is about what a caller compiles against, and the crates keep no state, touch no disk, network or clock and know no membership.

## Out of Scope

- **`pdn-keri`**, whose rules are ADR-0017's and serve the platform alone. It takes the new API as any caller does.
- **A wider subset of KERI or CESR.** Publishing changes what the crates promise, never what they read.
- **Whether and when to publish**, which the organization decides.

## Capabilities

None is settled. The answers land as requirements in the crate specs of [`kerita`](../../specs/components/mee-pdn/kerita/crate/spec.md) and [`kerita-cesr`](../../specs/components/mee-pdn/kerita-cesr/crate/spec.md).

## Impact

- **`crates/kerita`, `crates/kerita-cesr`**: the public types named above, the manifests, the READMEs, and the docs of public items.
- **`crates/pdn-keri`**: the imports and matches that follow the types.
- **The workspace**: `deny.toml` and the `[workspace.lints.rustdoc]` table of `Cargo.toml`, whose comments say that no crate is published, and a job for the lowest Rust version if that option is taken.
