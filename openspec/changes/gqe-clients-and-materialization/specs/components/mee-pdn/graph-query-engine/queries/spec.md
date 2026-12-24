## ADDED Requirements

### Requirement: A client's handle is held to its grant

A `Client` SHALL read through handles held to the partitions it is granted when each query runs. A query that names no partition SHALL read all of them. A client MAY ask for a handle on fewer. A handle on a partition outside the grant, or a query naming one, SHALL fail with a permission error rather than return less. A partition taken back from the grant SHALL be read by no handle already made.

**Example:** Alice grants her assistant five of her ten pods. It asks for medication records and gets those of the five. It asks for "Rio", one of the five, and gets that pod's. It asks for "Taxes", which she did not grant, and gets a permission error.

#### Scenario: A partition outside the grant contributes nothing

- **WHEN** a client granted "Ginger" finds notes, and "Travel" holds notes too
- **THEN** it finds those of "Ginger" alone

#### Scenario: Naming a partition outside the grant fails

- **WHEN** a client granted "Ginger" asks for a handle on "Travel", or looks up a node by key and name in "Travel"
- **THEN** it gets a permission error

#### Scenario: A revocation reaches handles already made

- **WHEN** a client's grant of "Ginger" is revoked after it made a handle on it
- **THEN** the handle's next query fails with a permission error
