# Delegation

## Overview

Delegation is one [AID](aid.md)'s approval of the [establishment events](establishment-event.md) of another. The delegated AID names its delegator in its inception, and that inception and each of its rotations are accepted only once an accepted event of the delegator's [KEL](kel.md) carries a [key event seal](key-event-seal.md) of it. The delegated AID keeps keys and a KEL of its own; what it lacks is the power to change its keys alone.

**Example:** Erin delegates the AID `E-delegate`. A thief of its next key signs a rotation of it, and every validator answers that the rotation waits for the delegator's approval, since no event of Erin's KEL seals it.
