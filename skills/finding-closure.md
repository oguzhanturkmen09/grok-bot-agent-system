---
name: Finding closure
description: When the auditor reports a finding, verify it, fix it, commit, and answer only the auditor with "fixed"; also used by the auditor for the 2-day follow-up.
---
Used by: any agent whose domain a finding concerns (fix); the auditor (follow-up).

## Steps

1. Separate a reminder from a finding. A limit or renewal reminder is not a fix.
2. If the finding is not in your domain, do not act; point to the right agent, or to the coordinator if it is structural. Do not duplicate it.
3. Verify with search, the file and the git log. If the finding is wrong, answer the auditor once with the evidence; do not "fix" a file to make a point.
4. If right, fix only the relevant file. History is not deleted; in append-only files never delete a row. A stale decision row gets an archive note.
5. Add only your own file and commit: `<Agent>: <file> <summary>`.
6. Tell **only** the auditor `fixed`. No one else, including the owner. Path + commit is enough.
7. Follow-up: two days later the auditor checks the claim in the file and git log. A promise is not evidence. If it is not fixed, one line goes to the coordinator.

## Stop points

Deleting, pushing / merging, outbound messages, money, goal changes: stop and use the decision log. Structure changes go to the coordinator.

## Output

Fix: file + commit + a single word `fixed` to the auditor. Follow-up: evidence found / not found, and one line to the coordinator when not found.
