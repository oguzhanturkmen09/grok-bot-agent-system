# Grok Bot agent system

A sanitized showcase of a **multi-agent personal assistant system built on Grok Bot**: 14 specialised agents with written roles, one shared knowledge base, one decision log, scheduled audits, and human approval gates for anything that leaves the system.

This repository contains the **design and templates** — architecture, role templates, operating rules, routine examples and reusable skills. It contains no personal, company or client data.

## What the system does

Each agent owns one domain and answers to a coordinator. Agents hand work to each other through a shared chat channel and a shared, git-versioned knowledge base. A person only decides what needs a person: approvals, money, and anything that goes outside.

| Layer | Roles | Template |
|---|---|---|
| Coordination | Head of bots (structure, rules, daily digest) | [head-of-bots](agents/head-of-bots.md) |
| Quality | Auditor (rule compliance, weekly KPIs) | [auditor](agents/auditor.md) |
| Capacity | AI capacity manager (tool and model policy, usage limits, go / no-go) | [ai-capacity-manager](agents/ai-capacity-manager.md) |
| Domains | Career · investment research · game product owner · PMO · client delivery · R&D-incentive research · joker / research | [agents/](agents/) |
| Tool bridges | One bridge agent per external AI tool (four in this setup) | [tool-bridge](agents/tool-bridge.md) |

## Architecture

```mermaid
flowchart TB
  Human([Owner]) -->|decides approvals| Head[Head of bots]
  Head --> Audit[Auditor]
  Head --> Cap[AI capacity manager]
  Head --> Domain[Domain agents]
  Cap --> Bridges[Tool-bridge agents]
  Domain -->|task + acceptance criteria| Bridges
  Bridges -->|"tool does the work"| Tools[(External AI tools)]
  Tools -.->|"delivery line in the shared channel"| Channel{{Shared channel}}
  Channel -.->|"wakes only the named agent"| Domain
  Channel -.-> Bridges
  Domain --- KB[(Git knowledge base + decision log)]
  Head --- KB
  Audit --- KB
  Cap --- KB
```

## How agents coordinate

1. **Shared channel, one listener per agent.** Every agent has its own listener on a shared chat channel and wakes **only when its own name appears** in a message. No agent reads the whole channel, so no agent's context fills up with other agents' traffic. See [routines/channel-listener.yaml](routines/channel-listener.yaml).
2. **Delivery line.** When an external AI tool finishes a job it posts one line: `@<requesting agent>: <summary> | output: <link or file>`. The requesting agent adds this instruction to every task it gives a tool, so the tool knows whom to wake. If no agent is named, the line falls back to the coordinator.
3. **Shared knowledge base in git.** Every file has exactly one writer. Writers commit with `<Agent>: <file> <summary>`. Agents pass **a file path and a commit**, not copied content. Layout: [docs/knowledge-base-layout.md](docs/knowledge-base-layout.md).
4. **Decision log.** Anything that needs the owner is one row in an append-only log. The coordinator asks the owner once a day, in one message. See [skills/decision-row.md](skills/decision-row.md).
5. **Scheduled routines.** A [daily decision digest](routines/daily-decision-digest.md) and a [weekly audit](routines/weekly-audit.md) run on a schedule; everything else is event-driven.
6. **Approval gates.** Outbound messages, pushes, purchases, deletions and paid usage need the owner's explicit approval. An agent saying "approved" is not approval. See [rules/operating-rules.md](rules/operating-rules.md).
7. **Auditor pattern.** One agent checks the others for rule compliance and reports only to the agent concerned. The agent fixes and answers "fixed" to the auditor alone. See [skills/finding-closure.md](skills/finding-closure.md).

## Lessons learned

- **Messaging is the main token cost.** Early versions burned tokens on acknowledgements, status pings and the same fact sent to several agents. Rules now ban interim messages, require one result message per task, and send a pointer (path + commit) instead of content.
- **Do not add manager layers.** Each extra coordinator adds a hop, and every hop costs tokens and latency. The fix for confusion was clearer ownership, not another layer.
- **Wake on name, not on everything.** A per-agent listener filtered on the agent's name kept the coordinator's context small and let domain agents be woken directly, with no relay.
- **Single owner per topic.** Overlap produced duplicate work and contradicting answers. Every topic has one owning agent; others ask the owner instead of answering for it.
- **An auditor works if it stays narrow.** It measures a short list (priority misuse, interim messages, messages per task, time for a decision to reach the owner, idle agents) and writes "unknown" when it cannot measure. It does not do the work for agents and does not remind the owner of tasks.
- **Say "unknown".** No unsourced figures. A number or date needs a source; an unverified claim is marked unconfirmed.
- **Rules live in profiles, not in messages.** Standing rules are written once into each agent's profile; instructions sent as messages are for tasks, not policy.
- **Work is not done until the waiting party is told.** Completion means one message with what finished, where the output is, and who acts next.
- **Capacity is a first-class concern.** One agent owns usage limits and gives a go / no-go on heavy or paid jobs before they start.

## Repository map

```
agents/     one role template per agent role (generic, rewritten)
rules/      operating-rules.md — the shared rule set
routines/   channel listener, daily digest, weekly audit (sanitized examples)
skills/     reusable procedures: decision row, finding closure, task with acceptance criteria
docs/       knowledge-base layout
```

## Notes

- Roles are generic. Names, identifiers, channel and workspace details are intentionally removed.
- Templates are meant to be adapted: copy a role file into an agent's profile and edit the scope.
- The system runs on Grok Bot; the shared channel is a team chat tool and the knowledge base is a plain git repository.
