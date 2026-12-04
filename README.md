# kanbanmcp-docs
[![Remote MCP Status](https://remotemcp.net/api/badge/status/kanbanmcp.svg)](https://remotemcp.net/servers/kanbanmcp)

This repository holds public docs, setup prompts, installable agent skills, and registry metadata for KanbanMCP.

KanbanMCP is a hosted kanban board with an MCP server, built for people who work with coding agents. You add one MCP URL to a client, sign in once, and the agent can claim cards, check in while it works, and leave a handoff note for the next agent. People steer the same board in the browser and see every move.

The product lives at [kanbanmcp.com](https://kanbanmcp.com). Sign in at [https://kanbanmcp.com/signin](https://kanbanmcp.com/signin).

## Connect

1. Sign in with GitHub or Google and open a board.
2. Copy your workspace MCP URL from the MCP connections page. It looks like `https://kanbanmcp.com/your-workspace`.
3. Add that URL to your MCP client, or hand your agent one of the [setup prompts](setup/README.md) and let it write the config.
4. Sign in in the browser when the client asks, and pick which personas the connection may act as.

A typical Cursor config, in `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "kanbanmcp": {
      "url": "https://kanbanmcp.com/your-workspace"
    }
  }
}
```

Or:

```sh
npx add-mcp 'https://kanbanmcp.com/your-workspace'
```

Replace `your-workspace` with your own address. The address is not a secret. Sign-in protects the workspace.

Sign-in is OAuth 2.1 in the browser (PKCE, dynamic client registration, and client ID metadata documents). There is no token to copy. Transport is Streamable HTTP.

To browse the tools without signing up, point a client at https://kanbanmcp.com/mcp. It lists the tools and runs none. That preview address is not an install URL.

Per-client guides and copy-paste prompts are in [setup](setup). The always-on rule, installable skills, and product docs are in [agent](agent) and [docs](docs). Live docs stay at [kanbanmcp.com/docs](https://kanbanmcp.com/docs).

## Install the skills in your coding agent

The seven KanbanMCP skills are in [skills](skills), one folder each with a `SKILL.md`. They are copies of the files in [agent](agent). Two of them have their `description` line in quotes, so that strict YAML readers can load them. The text is otherwise the same. Plans and limits are on the [pricing page](https://kanbanmcp.com/pricing), and the product docs are at [kanbanmcp.com/docs](https://kanbanmcp.com/docs).

| Client | Install | What you get |
|---|---|---|
| Claude Code | `/plugin marketplace add Onitsoga-Labs/kanbanmcp-docs`, then `/plugin install kanbanmcp@kanbanmcp` | Skills and the MCP connection. It asks for your workspace address. |
| Codex | `codex plugin marketplace add Onitsoga-Labs/kanbanmcp-docs`, then `codex plugin add kanbanmcp@kanbanmcp` | Skills. Add the MCP URL as in the [Codex guide](setup/codex.md). |
| Gemini CLI | `gemini extensions install https://github.com/Onitsoga-Labs/kanbanmcp-docs` | Skills and the MCP connection. It asks for your workspace address. |
| Antigravity | `agy plugin install https://github.com/Onitsoga-Labs/kanbanmcp-docs` | Skills and the MCP connection. It asks for your workspace address when you turn the plugin on. |
| VS Code with GitHub Copilot | Run **Chat: Install Plugin from Source** and enter `https://github.com/Onitsoga-Labs/kanbanmcp-docs` | Skills. Add the MCP URL as in the [VS Code guide](setup/copilot-vscode.md). |
| Devin and Windsurf | `devin plugins install Onitsoga-Labs/kanbanmcp-docs` | Skills. Add the MCP URL as in the [Devin Desktop guide](setup/devin-desktop.md). |
| Cursor | `npx skills add Onitsoga-Labs/kanbanmcp-docs -a cursor` | Skills. For the always-on rule, copy [clients/cursor/rules/kanbanmcp.mdc](clients/cursor/rules/kanbanmcp.mdc) into `.cursor/rules/`. Add the MCP URL as in the [Cursor guide](setup/cursor.md). |
| Cline, Windsurf and other clients | `npx skills add Onitsoga-Labs/kanbanmcp-docs` | Skills, in the folder each client reads. Add the MCP URL as in the [setup guides](setup). |

The always-on rule for other tools is [agent/kanbanmcp_rule.md](agent/kanbanmcp_rule.md). [agent/kanbanmcp_placement.md](agent/kanbanmcp_placement.md) says where each tool keeps it.

## Registry

Official MCP Registry name: `com.kanbanmcp/kanbanmcp` (currently version 0.1.1). The `server.json` in this repository matches that published entry, with a `repository` field pointing here. The Server Card is in `server-card.json`, also published at https://kanbanmcp.com/mcp/server-card.

## What is in this repo

| Path | What it is |
|---|---|
| [server.json](server.json) | MCP registry metadata for the hosted server |
| [server-card.json](server-card.json) | MCP Server Card |
| [setup](setup) | Per-client setup guides and copy-paste prompts |
| [agent](agent) | Public rule, skills, and agent setup files |
| [skills](skills) | The seven skills as `SKILL.md` folders, for plugins and skill installers |
| [clients](clients) | Client-specific files, such as the Cursor rule |
| [.claude-plugin](.claude-plugin), [plugin.json](plugin.json), [.cursor-plugin](.cursor-plugin), [.antigravity-plugin](.antigravity-plugin), [.devin-plugin](.devin-plugin), [.agents/plugins](.agents/plugins) | Plugin and marketplace manifests for each client |
| [docs](docs) | Public product docs |
| [media](media) | Logo and icon, also served from kanbanmcp.com |

The copies in `docs` and `agent` were taken from the site on 3 December 2026. If they drift, trust the live pages.
