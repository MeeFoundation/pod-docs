# AID

## Overview

An AID, KERI's autonomic identifier, is a self-certifying identifier bound to a [KEL](kel.md): either a basic prefix, which is the AID's one public key, or a self-addressing prefix, which is the [SAID](said.md) of the AID's inception event. Whoever can show the KEL proves control of the AID without asking any server, and the AID stays the same while the keys its KEL sets rotate.

**Example:** An identity's AID is `EHuuIxS7ZG31H211XyHDJREVpMGFDNvEtV_p8TFAoQyp`, the SAID of its inception; the phone's key `2AAEAG_owsSO…` signs that inception and is replaced at the next rotation, and the AID is not.
