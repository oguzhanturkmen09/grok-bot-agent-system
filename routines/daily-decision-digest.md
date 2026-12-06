# Daily decision digest

| | |
|---|---|
| Owner | Head of bots |
| Trigger | Schedule, once a day in the early evening for the next day's decisions (example: `0 18 * * *`, flexible timing) |
| Receiver | The owner, in one message |
| When empty | Send nothing |

## Prompt (generalized)

1. Read the decision log. Collect every row with status `OPEN`.
2. Drop rows already asked and unanswered within the last day unless their date is within 24 hours.
3. Group by owning agent. For each row: id, topic, the question, the options, the deadline.
4. Send **one** message to the owner. Plain language, a short list, one line per decision, options at the end of the line.
5. When the owner answers, update the row (`DECISION: <answer> (date)`) and tell only the owning agent, in one message.
6. If there are no open rows, send nothing.

## Why

Agents never ask the owner for approvals directly (except for actions due within 24 hours). One daily digest keeps interruptions to one, and keeps decisions in one durable place.
