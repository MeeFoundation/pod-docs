## MODIFIED Requirements

### Requirement: A graph survives a restart as it was written

A graph opened again in the directory it was kept in SHALL hold every node and relation its clients wrote before it was closed, each as it was written, and every client's registration. A client registered before SHALL write again with no new registration, and registering again with the version and ontology it holds SHALL change nothing. The graph SHALL be typed by the registry it is opened with.

**Example:** the notes pod-tool has written 50 notes into the partition of "Ginger". The app restarts and opens the graph in the same directory. Alice's screen asks for the newest 20 before the pod-tool writes anything, and gets "note 49" down to "note 30", and 50 in all.

#### Scenario: A graph opened again reads as before

- **WHEN** a client registers and writes 50 keys, with relations between their nodes and claims about 5 subjects, and the graph is closed and opened again in the same directory
- **THEN** it returns the same nodes, relations, subjects, finds and counts as before it was closed, and the client writes a new key with no new registration
