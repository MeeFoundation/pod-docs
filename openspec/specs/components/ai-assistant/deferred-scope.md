# What the Assistant's implementation leaves out on purpose

> **Created by Claude, awaiting proofread.** Not reviewed by a human - do not submit or circulate as approved.

The Assistant's ADRs describe the product as it is meant to be ([ADR-0025](../../architecture/adr/0025-ai-assistant.md), [ADR-0027](../../architecture/adr/0027-private-record-store.md), [ADR-0028](../../architecture/adr/0028-pod-tools-describe-their-api-to-the-assistant.md)). This note lists what its first implementation leaves out or does more simply, so that nobody reads an ADR as a list of what is built.

| subject | the decision | the first implementation |
|---|---|---|
| undo | every change can be undone (ADR-0025, DR-5) | no undo: a wrong change the user confirmed is repaired by hand |
| suggestions | the Assistant may prepare them and keeps the answers (ADR-0025, DR-5 and DR-7) | none |
| sensitive values | not disclosed to third parties (ADR-0025, DR-6) | leaves marked values out of what is sent to inference; masking and anonymizing are not tested |
| pod chats | reads them and does not post (ADR-0025, DR-4) | pod chats are not in the first MVP, so it reads none |
| signing and confirming | drafts wait for the user's approval (ADR-0025, DR-5) | has to be able to do both; how the user goes through it is refined afterwards |
| query API | the same as the pod-tools use (ADR-0025, DR-4) | starts with it; an API of the Assistant's own is to be tried as an experiment |

**Example:** Alice confirms a change to Ginger's note and then sees it is wrong. ADR-0025 has undo; the first implementation leaves her to edit the note herself.

## Experiments

An implementation decision can be tried in a prototype, to measure performance or to test the decision, before or while the decision is discussed, as pod-agent's prototype does.
