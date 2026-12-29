# Interaction event

## Overview

An interaction event, `ixn`, is an event of a [KEL](kel.md) that leaves the [AID](aid.md)'s keys, [thresholds](threshold.md) and [witnesses](witness.md) as they are and anchors seals alone. The current keys sign it, so it exposes no next key. An AID whose inception carries the [configuration trait](configuration-trait.md) `EO` takes none.

**Example:** Erin's AID delegates another: an interaction event at sequence number 1 of Erin's KEL carries the [key event seal](key-event-seal.md) of the delegated inception, and Erin's current key stays the one the inception set.
