---
name: Task with acceptance criteria
description: Give an external AI tool (through its bridge agent) a task with measurable acceptance criteria, or review a delivery as pass / fail / unconfirmed against those criteria.
---
Used by: the requesting agent (task and acceptance), the bridge agent (execution and verification).

## Steps

1. Check the tool and model policy and the latest usage reading. If the item is not covered, or capacity is short, ask the capacity manager. Heavy or paid work needs a go / no-go first.
2. Write concrete acceptance criteria: measurable success; prohibitions (no push / PR / merge); what will remain unconfirmed (real-device checks usually do).
3. Send the bridge **one** handover message (low priority by default): goal, criteria, prohibitions, output location. Add the delivery line: `@<requesting agent>: <summary> | output: <link or file>`.
4. The bridge runs the work in the external tool (a CLI where possible, in a single instruction with a self-check). The tool writes only into its own working folder, never straight into the shared knowledge base. The bridge does not replace the tool's output with its own local work.
5. The bridge verifies independently: tests, hashes, screenshots, line references. For every criterion: `pass / fail / unconfirmed` plus evidence. The tool saying "passed" is not enough.
6. Evidence goes to the evidence folder; commit only your own files.
7. One message to the requester: path, commit, the criteria table, next step.
8. The requester accepts, asks for a correction round, or rejects, based on the evidence, and updates the backlog. An agent saying "approved" is not approval.

## Stop points

Push, PR, merge, going live, force, deletion: only the owner. Paid usage or new credit: capacity manager + owner. Outbound messages and scope changes: stop.

## Output

| Criterion | Result (pass / fail / unconfirmed) | Evidence |
|---|---|---|

Delivery message: what finished, file + commit, what remains unconfirmed, next action.
