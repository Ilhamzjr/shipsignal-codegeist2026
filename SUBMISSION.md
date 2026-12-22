# Codegeist 2026 submission draft — ShipSignal

Deadline: 23 Dec 2026, 03:00 WIB (22 Dec 2026, 12:00 PT).
Category: **Apps for Software Teams**.
Bonus tracks targeted: **Best Agents (Rovo/Assignable agents)** and
**Best app with Atlassian MCP** (one submission can win one category
prize + one bonus).

## Project name

ShipSignal — Is it safe to ship?

## Tagline

A Rovo agent and MCP toolkit that scores Jira release readiness and
names the exact blockers in your way.

## About the project (Devpost description draft)

Every release, someone asks "are we safe to ship?" — and the answer is
scattered across blockers, overdue bugs, unassigned work, and issues
nobody has touched in weeks. ShipSignal turns that context into one
verdict inside Rovo.

Ask the ShipSignal agent "Is project KAN ready to ship?" and it returns a
0–100 readiness score, a READY TO SHIP / SHIP WITH CAUTION / DO NOT SHIP
verdict, every deduction explained, and the top risks to fix first, with
owners and due dates. Follow-ups list ranked release blockers, surface
stale work, and brief you on any single issue before standup.

The same four read-only actions are exposed as MCP tools
(`rovo:mcp`), so any agent in Rovo Studio can invoke ShipSignal — and
because the chat agent and the MCP tools share one deterministic scoring
engine, they can never disagree about whether you should ship.

Rovo narrates; ShipSignal computes. The score is a pure, unit-tested
function of live Jira data with published weights and caps. The app uses
no Forge LLMs, makes no external network calls, requests a single
read-only scope (`read:jira-work`), and runs every Jira call `asUser()`,
so it can only ever see what the person chatting can already see.

Built with: Atlassian Forge (`rovo:agent`, `rovo:mcp`, `action`
modules), Jira REST API via `@forge/api`, Node.js 24.

## Still needed before submitting

- [ ] Atlassian developer site + Rovo activated; `forge register`
      (real app id into manifest.yml), `forge deploy`, `forge install`.
- [ ] Seed demo project; verify all four actions live in Rovo chat and
      via an MCP-connected Rovo Studio agent.
- [ ] Judge install link (Forge app distribution / install link from
      developer console) pasted into Devpost "Access" field.
- [ ] Demo video < 5 min on YouTube (script: VIDEO-SCRIPT.md).
- [ ] Public repo link (GitHub) with README.
- [ ] Devpost account + project submission before the deadline.
