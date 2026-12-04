# Rules

Rules tell an agent how to work on a board. Agents read them and check work against them.

## Kinds

An entry is a `rule`, a `skill` or a `prompt`, with a title, a body and a priority. It says when it applies, never a file path, and `rules` records where an agent put it.

## How agents use them

Each claim brings the Brief and the rules, and `get_context` sends them again after a reset. Call `rules` before finishing. To propose a rule, call `raise` with the type `rule`. It lands as a Signal and a person decides.

## The KanbanMCP rule and skills

When you connect an agent, it offers to install a short KanbanMCP rule and a few skills in your project. The rule is always on. A skill loads when a task needs it. Ask your agent in your own words, or use the slash command your tool gives each skill.

| Name | Ask your agent | What it does |
| --- | --- | --- |
| kanbanmcp | Always on | The short rule: claim, check in, hand off, ask |
| kanbanmcp-manual | Loads when the agent works a card | The full manual, with common refusals |
| kanbanmcp-plan-project | "Plan this project" | Sets up the briefs, personas and columns, then turns a plan into linked cards |
| kanbanmcp-new-card | "Add a card for the login bug" | Writes one card with full context after a short question table |
| kanbanmcp-capture-work | "Capture the to-dos" | Turns to-dos, issues, failing tests or a bug report into cards, with no duplicates |
| kanbanmcp-work-as-persona | "Work as the reviewer" | Works the cards that fit one persona, highest priority first |
| kanbanmcp-all-hands | "All hands for 2 hours" | Runs every persona with sub-agents, highest priority first |
| kanbanmcp-update | "Update the KanbanMCP skills" | Replaces only the installed files that changed |

Each file starts with a Source line that says where it came from. The [index](https://kanbanmcp.com/agent/kanbanmcp_index.md) lists every file with its address. To install one later, ask your agent to install it from the index.

## Scope by plan

|  | Free | Starter | Team | Scale |
| --- | --- | --- | --- | --- |
| Board rules | Yes | Yes | Yes | Yes |
| Workspace rules | No | Yes | Yes | Yes |
| History, rollback, drift (in the app) | No | No | Yes | Yes |

See [Memory model](https://kanbanmcp.com/docs/memory#tiers) for the Brief.

---

This is the markdown copy of https://kanbanmcp.com/docs/rules
