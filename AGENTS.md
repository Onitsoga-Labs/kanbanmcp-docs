# Rules for agents in this repo

This repo is public. Anyone can read it, and its history stays public for ever. It holds only what helps people, MCP registries and listing sites find and connect KanbanMCP.

## What may go in

- Markdown docs, setup prompts, `README.md` and `llms.txt`.
- Registry metadata: `server.json`, `server-card.json`, `glama.json` and `smithery.yaml`.
- Client config that directories read: `.mcp.json` and `gemini-extension.json`. Use the placeholder workspace address, never a real one.
- Plugin and marketplace manifests for coding clients: `.claude-plugin/`, `plugin.json`, `.cursor-plugin/`, `.antigravity-plugin/`, `.devin-plugin/`, `.agents/plugins/` and `mcp_config.json`. They hold names, links and a prompt for the workspace address, never a real address.
- `agent/*.md`, `skills/<name>/SKILL.md` and `clients/cursor/rules/kanbanmcp.mdc`: a mirror of the files on kanbanmcp.com. The KanbanMCP maintainers write them with a sync from the source, which also raises the plugin version. Do not edit them here. A hand edit is overwritten by the next sync. `agent/README.md` is the one file in `agent/` that this repo owns.
- Images, such as the logo.
- Config examples inside Markdown: JSON, TOML, YAML and shell lines that a client needs. Write the MCP URL as `https://kanbanmcp.com/your-workspace`.
- Text that is already public on kanbanmcp.com. Copy it exactly. If a copy here disagrees with the site, the site is right.

## What never goes in

- Source code of the KanbanMCP server. This applies to whole files and to code pasted into Markdown. Do not add TypeScript, JavaScript or SQL blocks.
- CI workflows, scripts or any other file that runs.
- Secrets, keys and tokens, account ids, workspace, board and user ids, email addresses and customer data.
- How the service works inside, private numbers, internal names and the roadmap.
- Real persona or board names from anyone's workspace. Use roles, such as "a reviewer persona".

## How to change it

1. Commit with a GitHub noreply address only. Never use a real email.
2. Ask the owner before every push. A push cannot be taken back: a deleted file stays in history, forks and caches.
3. If a secret gets out, rotate it at once. Deleting the commit is not enough.
