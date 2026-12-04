# Setup guides and copy-paste prompts

These guides are snapshots of the public setup material on [kanbanmcp.com/agents](https://kanbanmcp.com/agents), taken on 3 December 2026. If something here disagrees with the site, trust the site.

Sign in at https://kanbanmcp.com/signin, open the MCP connections page, and copy your workspace MCP URL. It looks like `https://kanbanmcp.com/your-workspace`. The address is not a secret. Sign-in protects the workspace.

You can also hand your agent a prompt and let it write the config. Each guide below has the prompt for that app. For any other MCP client, use [any-mcp-client.md](any-mcp-client.md).

A quick add that many clients accept:

```sh
npx add-mcp 'https://kanbanmcp.com/your-workspace'
```

Swap in your own workspace address first.

To see the tools before you sign up, point a client at https://kanbanmcp.com/mcp. It lists the tools and runs none. That preview address is not an install URL.

| App | Config | Live page |
|---|---|---|
| [Cursor](cursor.md) | mcp.json | [cursor](https://kanbanmcp.com/agents/cursor) |
| [Claude Code](claude-code.md) | CLI, .mcp.json, Desktop app | [claude-code](https://kanbanmcp.com/agents/claude-code) |
| [Claude Desktop](claude-desktop.md) | Custom connector | [claude-desktop](https://kanbanmcp.com/agents/claude-desktop) |
| [Codex](codex.md) | CLI, config.toml | [codex](https://kanbanmcp.com/agents/codex) |
| [ChatGPT](chatgpt.md) | Developer-mode app | [chatgpt](https://kanbanmcp.com/agents/chatgpt) |
| [Grok Build](grok-build.md) | config.toml, CLI | [grok-build](https://kanbanmcp.com/agents/grok-build) |
| [Grok Bot](grok-bot.md) | In chat | [grok-bot](https://kanbanmcp.com/agents/grok-bot) |
| [Gemini CLI](gemini-cli.md) | CLI, settings.json | [gemini-cli](https://kanbanmcp.com/agents/gemini-cli) |
| [Antigravity](antigravity.md) | mcp_config.json | [antigravity](https://kanbanmcp.com/agents/antigravity) |
| [GitHub Copilot (VS Code)](copilot-vscode.md) | .vscode/mcp.json, .mcp.json | [copilot-vscode](https://kanbanmcp.com/agents/copilot-vscode) |
| [GitHub Copilot CLI](copilot-cli.md) | mcp-config.json, CLI | [copilot-cli](https://kanbanmcp.com/agents/copilot-cli) |
| [Devin Desktop (Windsurf)](devin-desktop.md) | mcp_config.json | [devin-desktop](https://kanbanmcp.com/agents/devin-desktop) |
| [Devin CLI](devin-cli.md) | CLI, mcp_config.json | [devin-cli](https://kanbanmcp.com/agents/devin-cli) |
| [Devin](devin.md) | Custom server | [devin](https://kanbanmcp.com/agents/devin) |
| [Zed](zed.md) | settings.json | [zed](https://kanbanmcp.com/agents/zed) |
| [JetBrains Junie](junie.md) | mcp.json | [junie](https://kanbanmcp.com/agents/junie) |
| [Amp](amp.md) | settings.json | [amp](https://kanbanmcp.com/agents/amp) |
| [Kiro](kiro.md) | mcp.json | [kiro](https://kanbanmcp.com/agents/kiro) |
| [Warp](warp.md) | MCP server JSON | [warp](https://kanbanmcp.com/agents/warp) |
| [Mistral Le Chat](mistral-le-chat.md) | Custom connector | [mistral-le-chat](https://kanbanmcp.com/agents/mistral-le-chat) |
| [Qwen Code](qwen-code.md) | settings.json, CLI | [qwen-code](https://kanbanmcp.com/agents/qwen-code) |
| [OpenCode](opencode.md) | opencode.json | [opencode](https://kanbanmcp.com/agents/opencode) |
| [Meta Muse Code](muse-code.md) | settings.json | [muse-code](https://kanbanmcp.com/agents/muse-code) |
| [Cline](cline.md) | cline_mcp_settings.json | [cline](https://kanbanmcp.com/agents/cline) |
| [Goose](goose.md) | config.yaml | [goose](https://kanbanmcp.com/agents/goose) |
| [LibreChat](librechat.md) | librechat.yaml | [librechat](https://kanbanmcp.com/agents/librechat) |
| [Open WebUI](open-webui.md) | External tool server | [open-webui](https://kanbanmcp.com/agents/open-webui) |
| [Replit](replit.md) | MCP server | [replit](https://kanbanmcp.com/agents/replit) |
| [Lovable](lovable.md) | Custom connector | [lovable](https://kanbanmcp.com/agents/lovable) |
| [Perplexity](perplexity.md) | Custom connector | [perplexity](https://kanbanmcp.com/agents/perplexity) |
| [Hermes](hermes.md) | config.yaml | [hermes](https://kanbanmcp.com/agents/hermes) |
| [OpenClaw](openclaw.md) | CLI, openclaw.json | [openclaw](https://kanbanmcp.com/agents/openclaw) |
| [Other / any MCP client](any-mcp-client.md) | one URL | [other](https://kanbanmcp.com/agents/other) |

The always-on rule, operating manual, and installable skills live in [../agent](../agent). Product docs live in [../docs](../docs).
