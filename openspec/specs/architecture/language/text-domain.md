# Text domain

## Overview

CESR writes every [primitive](cesr-primitive.md) and every group in 2 forms that hold the same bits: in Base64 URL characters, the text domain, and in bytes, the binary domain, 3 bytes for every 4 characters. A whole stream converts from one to the other without being parsed.

**Example:** The number 1 is `MAAB` in the text domain and the bytes `30 00 01` in the binary one.
