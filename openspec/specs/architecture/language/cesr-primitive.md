# CESR primitive

## Overview

A CESR primitive is one value, such as a key, a digest, a signature, a number or a tag, written as a code followed by the value in Base64 URL characters. The code says what the value is and, by itself or with a size written after it, how many characters it takes, so a reader needs no separator between 2 primitives.

**Example:** `1AAJAzab-oRBywLYIpK1zNIuih22BsBe0MgOEeNssEbQO86B` is a transferable P-256 key: the code `1AAJ` and 44 characters of value.
