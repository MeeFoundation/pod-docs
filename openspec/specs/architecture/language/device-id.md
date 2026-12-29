# Device id

## Overview

A device id names one device within one identity: a digest over a domain tag, the identity's [AID](aid.md) and the device's [record key](record-key.md) ([ADR-0017](../adr/0017-keri-identity-layer.md) DR-6). Every rule about one device refers to it by its device id, and a device id's record key never changes: a new record key is a new device id. The digest covers the AID, so a record key copied into another identity's [role statement](role-statement.md) gives another device id there.

**Example:** The phone whose record key is `2AAEAJecZjGqO8qS…CkMxSPBGOU` has the device id `EB2LnmjbZIWuBaao8_6DTjw6mQJLwQOhxgaLlImUMsS-` in the identity `EHuuIxS7ZG31H211XyHDJREVpMGFDNvEtV_p8TFAoQyp`, and `EIOd1qjk_pTuzpbroe9tb_Gw6TQ6DdNUOrNzbTlDNgbv` in Mallory's identity, which lists the same key.
