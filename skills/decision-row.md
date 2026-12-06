---
name: Decision row
description: Add or update a row in the decision log when something needs the owner's approval, an autonomous decision must be recorded, or an existing decision changes.
---
Used by: every agent (only its own prefix and rows).

## Steps

1. Search the decision log first. Never open a second row for the same question; update your own.
2. Rows are append-only; never delete. Number with your agent prefix and your own counter.
3. Columns: `ID | TOPIC | OWNING AGENT | QUESTION | OPTIONS | DATE | STATUS`. Unsourced claims are `unconfirmed` or `unknown`.
4. Status values:
   - `OPEN` — owner queue. Do not ask the owner directly; the coordinator asks once a day. Exception: action due in under 24 hours — the owner agent asks directly and still writes the row.
   - `DECISION: <answer> (date)` — only when the owner has answered.
   - `AUTONOMOUS: <decision> (reason, date)` — only if all five conditions hold (reversible, free, internal, non-destructive, obvious). When in doubt, use `OPEN`.
   - `CANCELLED` or `ARCHIVED` — with reason and date; the row stays.
5. Commit only your own file: `<Agent>: <file> <summary>`.
6. A row is not approval. Pushes, purchases and outbound messages need `DECISION` from the owner first.

## Stop points

Money, push / merge / pull request, outbound messages, deletion, goal changes: an `OPEN` row and the owner's approval. Structure changes belong to the coordinator.

## Output

One table row plus the commit hash. Send the requester a path and commit, not the content.
