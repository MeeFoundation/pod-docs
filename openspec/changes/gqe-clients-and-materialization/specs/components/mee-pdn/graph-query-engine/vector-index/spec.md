## ADDED Requirements

### Requirement: A search reaches only the partitions of its reader

A search SHALL name the index it searches and be made through a handle ([queries](../queries/spec.md)), the application's or a client's, and SHALL return only entries of the partitions that handle reads when the search runs ([ADR-0029](../../../../architecture/adr/0029-a-search-by-meaning-returns-only-what-its-reader-may-read.md)). The nearest entries SHALL be picked among those, so an entry of another partition takes no place in the result. A client SHALL be able to search within exactly those of its granted partitions it names, one or more, and naming one outside its grant SHALL fail with a permission error, at the time it is named or, once revoked, at the search. A client SHALL be given no access to the index or to the database it is kept in. A search naming an index that is not open SHALL be refused. The engine SHALL take an entry's partition as the index's owner gave it.

**Example:** in the index above, an assistant granted "Ginger" and not "Travel" asks for the 2 entries nearest to the passport's vector [0.9, 0.1, 0.0] and gets `ginger` alone.

#### Scenario: A nearer entry outside the grant is left out

- **WHEN** an index holds 500 entries of "Travel" and 3 of "Ginger", and a client granted "Ginger" alone asks for the 3 nearest to a vector that is closer to every entry of "Travel" than to any of "Ginger"
- **THEN** it gets the 3 entries of "Ginger"

#### Scenario: A client searches within the partitions it names

- **WHEN** a client granted "Ginger", "Travel" and "Rio" searches within "Ginger" and "Rio", in an index that holds a matching entry in each of the 3 and in "Taxes"
- **THEN** it gets the entries of "Ginger" and "Rio" alone, and naming "Taxes" among them is a permission error

#### Scenario: A grant taken back applies to the next search

- **WHEN** a client granted "Travel" and "Ginger" takes a handle, "Travel" is revoked, and it searches through that handle
- **THEN** no entry of "Travel" comes back

#### Scenario: A narrowed search fails once its partition is revoked

- **WHEN** a client takes a handle narrowed to "Travel", "Travel" is revoked, and it searches through that handle
- **THEN** it gets a permission error

#### Scenario: A client granted nothing finds nothing

- **WHEN** a client with no grant searches an index that holds entries
- **THEN** it gets no entry

#### Scenario: An index that is not open is refused

- **WHEN** a search names an index that was never made, or that its owner let go of
- **THEN** the search is refused

#### Scenario: An index is deleted while it is searched

- **WHEN** its owner deletes an index while searches run on it
- **THEN** each search returns its entries or finds no index, and nothing of the index is left

## MODIFIED Requirements

### Requirement: A search returns the nearest entries, nearest first

A search SHALL return at most the number of entries asked for, those nearest to the given vector by cosine distance among the entries the search reaches ([A search reaches only the partitions of its reader](#requirement-a-search-reaches-only-the-partitions-of-its-reader)), nearest first, each with its distance. It SHALL keep at least 1,000 candidates as it walks the index. A search of an index with no entries SHALL return nothing.

**Example:** in the index above, a search for the 2 entries nearest to [1.0, 0.1, 0.0] returns `passport`, then `licence`, and not `ginger`.

#### Scenario: The two nearest come back, nearest first

- **WHEN** an index holds the passport, the licence and Ginger's medicine, and a search asks for the 2 entries nearest to a vector close to the passport's
- **THEN** it returns the passport, then the licence

#### Scenario: An empty index finds nothing

- **WHEN** a search runs on an index with no entries
- **THEN** it returns no entry
