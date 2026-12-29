# CESR primitives

## Purpose

The CESR 2.00 [primitives](../../../../architecture/language/cesr-primitive.md) `kerita-cesr` reads and writes, in the [text domain](../../../../architecture/language/text-domain.md): keys, digests, plain and [indexed signatures](../../../../architecture/language/indexed-signature.md), numbers, tags, Base64 strings, [count codes](../../../../architecture/language/count-code.md) and the [genus-version code](../../../../architecture/language/genus-version-code.md), each read as keripy, the reference implementation, reads it, within the codes of the subset [kerita](../../kerita/encoding/spec.md) uses; every other code is refused as unsupported. Events, messages and the rules of KERI are kerita's.

## Requirements

### Requirement: A primitive of the subset reads as keripy reads it
The crate SHALL read a primitive or an indexed signature whose code is in the subset to the code, value and indices keripy reads it to, and SHALL write it back to its own text. It SHALL refuse as unsupported a primitive whose code is outside the subset or unknown to its code table, since a code it does not know may be one a newer keripy reads. It SHALL refuse as malformed a primitive keripy refuses under a code of the subset, and a text that starts with no primitive's code: a character outside the Base64 URL alphabet, a count code, a code cut short. The code alone SHALL decide the first of the two, so that nothing under a code outside the subset is parsed.

**Example:** 8 texts, all but the last from the corpus.

| input | keripy | the crate |
|---|---|---|
| `1AAJAzab-oRBywLYIpK1zNIuih22BsBe0MgOEeNssEbQO86B` | P-256 key, code `1AAJ` | the same, written back as the same 48 characters |
| `2EAAACB43Hl4…` | P-256 signature, index 0, ondex 2 | the same |
| `2AAEALjy9oZv34oY…` | ML-DSA-65 key, code `2AAE` | the same, written back as the same 2,608 characters |
| `3GAABAAAdXpiIexC…` | ML-DSA-65 signature, index 1, ondex 0 | the same, written back as the same 4,420 characters |
| `1AABAg299p5IMvuw71HW…` | secp256k1 key, code `1AAB` | refused as unsupported |
| `AA_Z0jw5JCQwn2v7…` | refused: its pad bits are not zero | refused as malformed |
| `hello` | refused: no code `h` | refused as unsupported |
| `1!AA` | refused: no code | refused as malformed |

#### Scenario: A primitive of the subset reads to keripy's code and value
- **WHEN** a primitive or an indexed signature of the corpus whose code is in the subset is read
- **THEN** the crate reads it to keripy's code, value and indices, and writes it back to its own text

#### Scenario: A code outside the subset is unsupported
- **WHEN** a primitive whose code keripy reads but the subset does not hold is read, or one under a code neither table holds, such as `hello`
- **THEN** the crate refuses it as unsupported

#### Scenario: A primitive keripy refuses under a code of the subset is malformed
- **WHEN** a primitive keripy refuses is read whose code the subset holds, such as an indexed signature with non-zero pad bits or a number whose value carries Base64 padding
- **THEN** the crate refuses it as malformed

#### Scenario: A text that starts with no code is malformed
- **WHEN** a text is read as a primitive or as an indexed signature where a character of the code is outside the Base64 URL alphabet, where a count code stands, or where the code is cut short
- **THEN** the crate refuses it as malformed

### Requirement: Count codes and the genus-version code read as keripy reads them
The crate SHALL read a count code of the subset, in its small form or its big one, to the code and the number of quadlets keripy reads it to, and SHALL refuse as unsupported a count code outside the subset. It SHALL read the genus-version code `-_AAA` to the CESR version its 3 digits name, apart from the count codes, since it carries a version and no length.

**Example:** 3 count codes of the corpus.

| input | keripy | the crate |
|---|---|---|
| `-KAW` | `-K`, 22 | controller signatures, 22 quadlets |
| `--CAABAA` | `--C`, 4,096 | attachment group, 4,096 quadlets, read in its big form |
| `-_AAACAA` | `-_AAA`, count 8,192 | the genus-version code naming CESR 2.00 |

#### Scenario: A count code reads as keripy reads it
- **WHEN** a count code of the corpus is read
- **THEN** the crate reads it to keripy's code and number of quadlets when it is in the subset, and refuses it as unsupported when it is not

#### Scenario: The genus-version code names its version
- **WHEN** `-_AAACAA` or `-_AAABAA` is read
- **THEN** the crate reads CESR 2.00 or CESR 1.00 respectively, and takes the code's 8 characters

### Requirement: What the crate writes holds the whole of what it was given
A tag, a group header and a Base64 string SHALL be written so that reading them back gives what the caller gave, or SHALL be refused. A tag whose text is longer or shorter than its code holds, or holds a character outside the Base64 URL alphabet, SHALL be refused as malformed, where keripy cuts a longer one to the code's length. A group header SHALL be written in its small form up to 4,095 quadlets and in its big form past them; one longer than the big form's 5 digits count, 1,073,741,823 quadlets, SHALL be refused as malformed, and one under a count code outside the subset as unsupported. A Base64 string SHALL be written as keripy writes it, under a small code up to 4,095 quadlets and under a big one past them.

**Example:** 6 calls and what they write.

| call | written |
|---|---|
| the tag `icp` under `X` | `Xicp` |
| the tag `icpx` under `X` | refused as malformed; keripy writes `Xicp` |
| the tag `é` under `0J`, which holds one character | refused as malformed |
| a group `-K` of 22 quadlets | `-KAW` |
| a group `-C` of 4,096 quadlets | `--CAABAA` |
| a weighted threshold's text of 16,383 characters | `7AAAABAA…`, 4,096 quadlets |

#### Scenario: A tag its code does not hold is refused
- **WHEN** a tag is written from a text longer or shorter than its code holds, or with a character Base64 lacks, one of several bytes included
- **THEN** the crate refuses it as malformed and writes nothing

#### Scenario: A group header counts its whole group
- **WHEN** the header of a group of 4,095, of 4,096 or of 1,073,741,823 quadlets is written, then that of a group one quadlet longer
- **THEN** the first is small, the next 2 are big, each read back to its count, and the last is refused as malformed

#### Scenario: A long Base64 string takes a big code
- **WHEN** a Base64 string of 4,096 quadlets is written, for each of the 3 numbers of lead bytes its length may call for
- **THEN** it is written under `7AAA`, `8AAA` or `9AAA` as keripy writes it, and reads back to its text

### Requirement: A signature verifies under a key of its own algorithm
A signature SHALL verify only under a key whose algorithm is the signature's, over the exact bytes it signed. A P-256 signature SHALL verify with either of its S values, as keripy verifies it. An ML-DSA-65 signature SHALL verify as FIPS 204 defines it for pure ML-DSA with an empty context, in its plain and its indexed form.

**Example:** one Ed25519 signature over the bytes `event`.

| checked under | over | verifies |
|---|---|---|
| its own key, code `D` | `event` | yes |
| its own key | `other` | no |
| a P-256 key, code `1AAJ` | `event` | no |

#### Scenario: A signature verifies under its own key alone
- **WHEN** an Ed25519 signature is checked under its own key over other bytes, or under a P-256 key over the bytes it signed
- **THEN** it does not verify, where it verifies under its own key over the bytes it signed

#### Scenario: A P-256 signature verifies with either S value
- **WHEN** a P-256 signature is checked with its high S value in place of its low one
- **THEN** it verifies

#### Scenario: An ML-DSA-65 signature verifies under its own key alone
- **WHEN** an ML-DSA-65 signature, plain or indexed, is checked under its own key over the bytes it signed, then over other bytes and under another ML-DSA-65 key
- **THEN** it verifies the first time alone
