# Non-transferable

## Overview

A key or an [AID](aid.md) is non-transferable when its code says that its control never passes to another key: `B`, `1AAI` and `2AAD` for an Ed25519, a P-256 and an ML-DSA-65 key, where `D`, `1AAJ` and `2AAE` are the transferable ones. An AID that is a non-transferable key keeps that key for good and takes no rotation. A [witness](witness.md)'s AID is one, so its [receipt](receipt.md) is checked against the AID itself, with no [KEL](kel.md) to fold.

**Example:** Witness 1 of an identity has the AID `2AAD…`, 2,608 characters, and its receipts are checked with the key those characters hold. The phone's key `2AAE…` is as long, and the next rotation replaces it.
