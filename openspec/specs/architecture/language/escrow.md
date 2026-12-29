# Escrow

## Overview

An escrow is where a validator keeps an event it cannot accept yet, to try it again once what the event waits for has come: the event before it, more signatures, more [receipts](receipt.md) or a delegator's approval. An event in escrow changes no [key state](key-state.md). keripy keeps its escrows in its database; `kerita` keeps none, answers what an event waits for and leaves keeping it to its caller.

**Example:** Rotation 3 of Alice's identity reaches Bob's phone before rotation 2. `kerita` answers that it waits for the prior event, the phone keeps it, and gives it again once rotation 2 is accepted.
