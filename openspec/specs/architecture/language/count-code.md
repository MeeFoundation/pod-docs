# Count code

## Overview

A count code opens a group of [CESR primitives](cesr-primitive.md): it names what the group holds and counts its length in quadlets, 4 characters each. The small form counts with 2 digits, up to 4,095 quadlets, and the big one, with a second `-` in front, with 5. A reader so knows a group's size before it reads any of it.

**Example:** `-KAW` opens a group of controller signatures 22 quadlets long, 88 characters: one indexed signature under a P-256 key. `--CAABAA` opens an attachment group of 4,096 quadlets.
