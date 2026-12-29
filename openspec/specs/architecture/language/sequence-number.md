# Sequence number

## Overview

The sequence number of an event is its position in its [KEL](kel.md), 0 for the inception and one higher for each event after it. An event follows another when its sequence number is one higher and it names the other's [SAID](said.md) as its prior digest. Two different events of one [AID](aid.md) at one sequence number are rivals, and [duplicity](duplicity.md) when both are signed as the KEL demands.

**Example:** The key state of Alice's identity is at sequence number 3. Rotation 4 is weighed as the next event, rotation 6 waits for the 2 before it, and another rotation 3 is a rival of the accepted one.
