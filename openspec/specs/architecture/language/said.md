# SAID

## Overview

A SAID, a self-addressing identifier, is the digest of some data written into the data itself: the field that holds it is filled with `#` characters while the digest is computed, and the digest then takes their place. Whoever holds the data checks the SAID by computing it again, so one SAID names one content. Every event of a [KEL](kel.md) carries its own and names the one before it by its SAID, and a self-addressing [AID](aid.md) is the SAID of its inception.

**Example:** The one-key inception of keripy's tests, 188 characters long, carries the SAID `ENcf5ii15MsVCx7wxKi4muIodYJULhkOaEbvbz4cF3d4`; with the last character of that field changed to `5`, the digest computed again differs from the field, and the event is refused.
