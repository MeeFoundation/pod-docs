# Seal source couple

## Overview

A seal source couple is an attachment of a delegated event that names, by its [sequence number](sequence-number.md) and its [SAID](said.md), the event of the delegator's [KEL](kel.md) whose [key event seal](key-event-seal.md) approves the delegated one. It says where to look and approves nothing itself: the approval of a [delegation](delegation.md) is the seal, and `kerita` reads it from the delegator's KEL alone.

**Example:** The inception of the AID `E-delegate` travels with a couple naming sequence number 1 and the SAID of rotation 1 of Erin's KEL. A couple that names Erin's inception instead changes nothing for `kerita`, which finds the seal in rotation 1.
