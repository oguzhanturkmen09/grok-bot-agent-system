# Knowledge base layout

A plain git repository with no remote. Every file has exactly one writer. Agents commit with `<Agent>: <file> <summary>`.

| Path | What | Writer |
|---|---|---|
| `rules.md` | Full rule text | Coordinator |
| `directory.md` | Agent list: name, id, domain, parent | Coordinator |
| `README.md`, `CHANGELOG.md` | Folder table and structure change log | Coordinator |
| `decision-log.md` | The single approval queue for the owner (append-only) | Each agent adds its own rows |
| `backlog.md` | Work items between agents | The item's owner |
| `kpi.md` | Weekly KPI | Auditor |
| `tool-policy.md` | Tool and model selection policy | Capacity manager |
| `usage-approvals.md` | Approval record for jobs that consume limits | Capacity manager |
| `memory/facts.md` | Verified one-line team facts | Each agent adds its own |
| `memory/check-log.md` | Limit / usage / routine checks (append-only) | Each agent adds its own |
| `plans/` and `plans/evidence/` | Development plans, reviews, evidence, test output | Plan owner / producer |
| `kb/` | One knowledge base per agent | That agent |
| `projects/` | Project outputs | Project owner |
| `reports/` | Structure and audit reports; skill candidates | Coordinator |
| `skill-drafts/` | Shared skill drafts | Coordinator |
| `archive/` | Retired agents' handover notes (read-only) | Coordinator |

## Where things go

- Anything that needs the owner → a new row in `decision-log.md`, prefixed with the agent.
- Work between agents → your own row in `backlog.md`.
- A verified lasting fact → `memory/facts.md`. Check for duplicates first.
- A limit / usage check → `memory/check-log.md`.
- Repeated flows → look in the shared skill library first; request a new skill in the weekly audit.
- In messages, send `path + commit`, not content.
