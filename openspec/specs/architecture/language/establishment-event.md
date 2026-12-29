# Establishment event

## Overview

An establishment event is an event of a [KEL](kel.md) that sets who controls the [AID](aid.md): its current keys, the [digests of its next keys](next-key-digest.md), the [thresholds](threshold.md) of both and its [witnesses](witness.md). The first one is the inception, which creates the AID at [sequence number](sequence-number.md) 0; every later one is a rotation, which replaces the current keys and is signed by keys the previous establishment event committed to. The events are named `icp` and `rot`, and `dip` and `drt` in the KEL of an AID under [delegation](delegation.md). An [interaction event](interaction-event.md) sets none of this.

**Example:** An identity's KEL opens with its inception by the phone's key; rotation 1 adds the laptop's key, and rotation 2 replaces both keys by the next ones. All 3 are establishment events.
