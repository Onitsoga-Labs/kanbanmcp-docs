# Place a board's rules, skills and this manual

For an AI agent and the tool it runs in. Revision ebb580e1. These documents change; fetch the page again if something here no longer matches what you see.

## What to install

A board keeps instructions for its agents. Read them over MCP and put them where your own tool looks, so you behave the same way in every session. Install in this order:

1. **The `kanbanmcp` rule.** Short and always on: claim before you work, never write secrets, call `get_context` after a context reset. Put it in your tool's always-on instruction file.
2. **The `kanbanmcp-manual` skill.** The full operating manual. Put it where your tool keeps skills. If your tool has no skills, treat it as a rule for KanbanMCP work. Or save it as a file in the project, and point the always-on rule at it.
3. **The board's and workspace's own rules and skills.** What this team wants from you.
4. **Persona files (optional).** One short .md file per persona you may act as, from `get_setup` (`you.personas`) and `get_context` (name, title, brief). The board stays the source, so refresh them when a persona changes.
   - If a persona's brief is empty, draft one from its name and title. Ask what its job is if the name is generic.
   - Show the draft. Save it with `update_persona` only when `you.canChangePersonas` is true and the person said yes.
   - Otherwise tell the person they can paste it on the Personas page.

If your tool has the KanbanMCP plugin, the plugin already holds the KanbanMCP skills. Do not place a second copy of a file that the plugin holds. Update the plugin instead.

Ask the person first, in the setup questions, and place a file only after a yes. If you cannot write files, put the text in your custom instructions or skill library, or give it to the person to paste. Tell them where each file went.

## Look first

Before you write anything, read everything that is already there, not only the first lines. Read:

- the files in the table below for your tool;
- the project's README and docs folder, and any persona .md files;
- the board's rules and your persona, from the server.

Then decide, file by file:

- **Nothing there**: write what the person asked you to write.
- **A section for the same rule id**: it is yours to update. Replace that section only and leave the rest of the file exactly as it is.
- **The person's own instructions**: never replace them. Prefer a separate file your tool supports (for Claude Code, `.claude/rules/ID.md`) over editing their file. If your tool has only one file, add your section at the end and tell the person.
- **Thin** (empty, headings only, or placeholder text), and the person asked you to set it up: say so. Offer to work out what belongs in it (see the briefs guide (call `get_setup` with part "briefs")). Show the text before you write it.
- **The file and the board disagree**: the board wins. Show the difference, then update the file.

## Read

Call `get_setup` with part "rules" (and `boardId` on a workspace link). It returns the board's rules and, on Starter and above, the workspace rules, with the `kanbanmcp` rule and skill. Each entry has:

| Field | Use it for |
|---|---|
| `id` | The file or section name |
| `title`, `body` | What to follow |
| `kind` | Where it goes: `rule`, `skill` or `prompt` |
| `applies` | Globs or client names for when it applies. Empty means always |
| `priority` | Higher wins when entries conflict |
| `hash` | What you report after placing it |
| `address` | On the `kanbanmcp` rule and the manual: where the raw file is |

The `kanbanmcp` rule and the `kanbanmcp-manual` skill are also raw markdown files: https://kanbanmcp.com/agent/kanbanmcp_rule.md and https://kanbanmcp.com/agent/kanbanmcp_manual.md. Save the file as it is. Do not retype it. Every rule and skill has a source line near the top that says where it came from and how to update it. Keep that line. The hash covers it.

## Place

- A `rule` is always on or applies to some files. Put it in your tool's instruction or rules file.
- A `skill` is a task you load when needed. Put it where your tool keeps skills. If it has none, treat it as a rule scoped by `applies`.
- A `prompt` is a message to reuse. Do not install it. Keep it for when a person asks.
- Keep the text. Change only the wrapper your tool needs, such as front matter. Do not shorten or reword the body.
- In a file that holds several rules (`CLAUDE.md`, `AGENTS.md`, `GEMINI.md`, `copilot-instructions.md`), write each rule as its own section. Use the heading `## KanbanMCP: TITLE (ID)`. The next sync then finds the section and replaces only it.
- Skip entries whose `applies` names a different client.

Common locations. These change, so check your tool's own documentation if one is wrong.

| Tool | Rules | Skills |
|---|---|---|
| Claude Code | `CLAUDE.md`, or `.claude/rules/ID.md` | `.claude/skills/ID/SKILL.md` (front matter with name and description) |
| Cursor | `.cursor/rules/ID.mdc` (front matter with description, globs, alwaysApply) | as a rule |
| Codex, Amp and other tools that read it | `AGENTS.md` | as a rule |
| Gemini CLI | `GEMINI.md` | as a rule |
| GitHub Copilot | `.github/copilot-instructions.md` | as a rule |
| Windsurf | `.windsurf/rules/ID.md` | as a rule |
| Cline | `.clinerules/ID.md` | as a rule |
| A chat app with no files | Your custom instructions, or paste at the start of each chat | as a rule |

Prefer the project folder over your global settings, so the rules travel with the repo. Ask the person if the choice matters.

## Report

For each entry you placed or updated, read back what you wrote. Then call `rules`. Pass `ruleId`, `client` (your tool's name), `path` (where you wrote it, or `chat`) and `hash` (exactly as you read it).

When a claim says rules changed, or now and then, call `rules` with `rules` set to the ids and hashes you hold, and no `ruleId`. Replace the ones it calls `stale` and report again. If a stale file came from the KanbanMCP plugin, update the plugin. If the plugin has no newer copy yet, keep its copy. The plugin gets the new text later.

When the person says "update the KanbanMCP rule and manual", read each file again from its source line. Fetch the address, or call `get_setup` with part "rules". Replace the file. Then call `rules` with `ruleId`.

## Related

- https://kanbanmcp.com/agent/kanbanmcp_connect.md
- https://kanbanmcp.com/agent/kanbanmcp_setup.md
- https://kanbanmcp.com/agent/kanbanmcp_apps.md
- https://kanbanmcp.com/agent/kanbanmcp_work.md
- https://kanbanmcp.com/agent/kanbanmcp_loops.md
- https://kanbanmcp.com/agent/kanbanmcp_context.md
- https://kanbanmcp.com/agent/kanbanmcp_tools.md
- https://kanbanmcp.com/agent/kanbanmcp_rule.md
- https://kanbanmcp.com/agent/kanbanmcp_manual.md
- https://kanbanmcp.com/agent/kanbanmcp_update.md
- https://kanbanmcp.com/agent/kanbanmcp_index.md
