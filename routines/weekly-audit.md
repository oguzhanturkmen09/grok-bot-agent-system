# Weekly audit

| | |
|---|---|
| Owner | Auditor |
| Trigger | Schedule, once a week (example: `0 9 * * 1`, flexible timing) |
| Receiver | The agent concerned for each finding; the head of bots only for structure issues and fixes not done within 2 days |
| When empty | Write the KPI block; send no findings |

## Prompt (generalized)

1. **KPI block** (written to the KPI file; write `unknown` for anything not measurable):
   - share of high-priority messages (target under 20%)
   - interim or duplicate messages
   - messages per task
   - time for a decision to reach the owner (decision date → answer)
   - agents idle for 7 days (no commits)
2. **Hygiene checks:** uncommitted changes; autonomous decisions that broke the five conditions; broken file paths; tool access by anyone other than the matching bridge; missed deadlines; overlapping ownership; stale information.
3. **Findings:** per agent, `agent | finding | suggestion`, at most 8 lines, low priority, sent only to that agent.
4. **Follow-up:** two days after a finding, verify the claimed fix in the file and git log. If missing, send one line to the head of bots.
5. Sample three examples of reasoning evidence per week.

The auditor does not do the work for other agents and does not remind the owner of tasks.
