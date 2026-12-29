# Next-key digest

## Overview

A next-key digest is the digest of a key an [establishment event](establishment-event.md) commits to for the next rotation. The event lists the digests, one slot per key, and the keys themselves stay unseen until they sign, which KERI calls pre-rotation: a thief of the current keys cannot rotate the [AID](aid.md), because a rotation is signed by keys whose digests the previous establishment event lists. A KEL whose latest establishment event lists no next-key digest takes no further event, an interaction event included.

**Example:** Rotation 3 of an identity lists 3 next-key digests, the phone's, the laptop's and the paper's. The laptop signs rotation 4 with the key whose digest is in slot 1, and the paper's key, which signs nothing, stays unseen.
