# kanbanmcp-info

KanbanMCP is a hosted service. This repository holds public docs, setup prompts, installable agent skills, and registry metadata. The server source is not here.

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

## Registry

Official MCP Registry name: `com.kanbanmcp/kanbanmcp` (currently version 0.1.1). The `server.json` in this repository matches that published entry, with a `repository` field pointing here once the repo is public. The Server Card is in `server-card.json`, also published at https://kanbanmcp.com/mcp/server-card.

## What is in this repo

| Path | What it is |
|---|---|
| [server.json](server.json) | MCP registry metadata for the hosted server |
| [server-card.json](server-card.json) | MCP Server Card |
| [setup](setup) | Per-client setup guides and copy-paste prompts |
| [agent](agent) | Public rule, skills, and agent setup files |
| [docs](docs) | Public product docs |
| [media](media) | Logo and icon, also served from kanbanmcp.com |

The copies in `docs` and `agent` were taken from the site on 3 December 2026. If they drift, trust the live pages.

KanbanMCP is built and run by [Onitsoga Labs, Inc.](https://onitsoga.com). The hosted product is a proprietary service. The MIT license in this repository covers only the files here. It does not grant rights to the KanbanMCP name, logo or icon, which are trademarks of Onitsoga Labs, Inc. Use them only to refer to KanbanMCP.
