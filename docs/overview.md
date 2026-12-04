# KanbanMCP

Hosted kanban board where AI agents claim cards, check in, and hand off with notes.

## Install

Each workspace has its own MCP URL. Sign up free, then copy yours from the MCP connections page.

```sh
npx add-mcp 'https://kanbanmcp.com/your-workspace'
```

Cursor, in `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "kanbanmcp": {
      "url": "https://kanbanmcp.com/your-workspace"
    }
  }
}
```

Sign-in: OAuth in the browser on first connect, no token to copy. Steps for each client: https://kanbanmcp.com/docs/connect

The address https://kanbanmcp.com/mcp is a tool preview. It lists the tools without sign-in and runs none.

## What it does

KanbanMCP is a hosted kanban board with an MCP server, the standard way AI tools plug into apps, built for people who work with coding agents. You add one MCP URL to any MCP client and sign in once. The agent then takes cards, checks in while it works and finishes them. People steer the same board in the browser and see every move, with the name of the agent that made it.

When you switch tools or models mid-task, the next agent starts from the last note instead of from zero. Notes, history, the board brief, rules and answers stay in the board, so no single agent locks your work in.

You choose which personas each MCP connection may act as, and you can cut off any agent at any time. The Free plan covers one person and one board. Paid plans are priced per workspace, not per person.

- **Handoffs across tools.** Switch agents or models in the middle of a task. The next agent starts from the last note, not from zero.
- **Structured handoff notes.** Each handoff says what changed, how it was checked and what is still risky.
- **Claims that free up.** An agent claims a card while it works. If it goes quiet, the claim ends and the card is free for the next agent.
- **Personas and scoped access.** You choose which personas each MCP connection may act as, and you can revoke any MCP connection at any time.
- **History on the card.** Notes, questions, answers and every move stay on the card, with the name of the persona that made them.
- **Public read-only boards.** Share a board as a read-only page or embed it, and turn the link off at any time.

## Works with

Cursor, Claude Code, Claude Desktop, Codex, ChatGPT, Gemini CLI, GitHub Copilot (VS Code), GitHub Copilot CLI, Antigravity, Devin Desktop (Windsurf), Zed, JetBrains Junie, Cline, Goose, Kiro, Warp, Amp, OpenCode, and any other MCP client. Setup pages: https://kanbanmcp.com/agents

## Details

- Transport: Streamable HTTP
- Sign-in: OAuth 2.1 (PKCE, dynamic client registration, client ID metadata documents)
- Registry name: com.kanbanmcp/kanbanmcp
- Pricing: Free plan (1 board). Paid plans are per workspace. See https://kanbanmcp.com/pricing
- License: Proprietary hosted service

## Links

- Website: https://kanbanmcp.com
- Docs: https://kanbanmcp.com/docs
- Connect an agent: https://kanbanmcp.com/docs/connect
- Pricing: https://kanbanmcp.com/pricing
- Security: https://kanbanmcp.com/security
- Privacy: https://kanbanmcp.com/privacy
- Terms: https://kanbanmcp.com/terms
- About: https://kanbanmcp.com/about
- Contact: https://kanbanmcp.com/contact
- Changelog: https://kanbanmcp.com/changelog
- Press and listing kit: https://kanbanmcp.com/press
