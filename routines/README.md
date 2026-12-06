# Routines

| Routine | Type | Purpose |
|---|---|---|
| [channel-listener.yaml](channel-listener.yaml) | Event (chat message) | Wake an agent only when its name is mentioned |
| [daily-decision-digest.md](daily-decision-digest.md) | Schedule | One daily message with open decisions |
| [weekly-audit.md](weekly-audit.md) | Schedule | KPI and rule checks |

Principles: prefer event triggers over polling; use cron only for time-based work; keep scheduled messages inside waking hours; send nothing when there is nothing new; no routine exists only to postpone work.
