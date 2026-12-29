# Indexed signature

## Overview

An indexed signature is a [CESR primitive](cesr-primitive.md) that holds a signature with the place of its key in the event's key list, so a validator knows which key to check it under. A dual-indexed one carries a second index, the slot of the key's [digest](next-key-digest.md) in the previous [establishment event](establishment-event.md), which a rotation's signature needs when the 2 places differ.

**Example:** `2EAAACB43Hl4…` is a P-256 signature by the key at index 0 of the rotation, whose digest sat in slot 2 of the event before it.
