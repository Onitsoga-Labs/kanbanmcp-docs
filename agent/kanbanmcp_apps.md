# Add KanbanMCP to your app, exactly

For an AI agent. Revision 6b0c6449. These documents change; fetch the page again if something here no longer matches what you see.

Find your app, replace MCP_URL with the MCP URL, and add it as a remote MCP server named `kanbanmcp`. If your app is not here, use the shape in `https://kanbanmcp.com/agent/kanbanmcp_connect.md` and your app's own MCP documentation. The sign-in is always OAuth in the browser: there is no token to paste.

| App | Kind | Entry |
|---|---|---|
| Cursor | Editor | mcp.json |
| Claude Code | Terminal | CLI, .mcp.json, Desktop app |
| Claude Desktop | Chat app | Custom connector |
| Codex | Terminal | CLI, config.toml |
| ChatGPT | Chat app | Developer-mode app |
| Grok Build | Terminal | config.toml, CLI |
| Grok Bot | Chat app | In chat |
| Gemini CLI | Terminal | CLI, settings.json |
| Antigravity | Editor | mcp_config.json |
| GitHub Copilot (VS Code) | Editor | .vscode/mcp.json, .mcp.json |
| GitHub Copilot CLI | Terminal | mcp-config.json, CLI |
| Devin Desktop (Windsurf) | Editor | mcp_config.json |
| Devin CLI | Terminal | CLI, mcp_config.json |
| Devin | Hosted builder | Custom server |
| Zed | Editor | settings.json |
| JetBrains Junie | Editor | mcp.json |
| Amp | Terminal | settings.json |
| Kiro | Editor | mcp.json |
| Warp | Terminal | MCP server JSON |
| Mistral Le Chat | Chat app | Custom connector |
| Qwen Code | Terminal | settings.json, CLI |
| OpenCode | Terminal | opencode.json |
| Meta Muse Code | Terminal | settings.json |
| Cline | Editor | cline_mcp_settings.json |
| Goose | Terminal | config.yaml |
| LibreChat | Self-hosted | librechat.yaml |
| Open WebUI | Self-hosted | External tool server |
| Replit | Hosted builder | MCP server |
| Lovable | Hosted builder | Custom connector |
| Perplexity | Chat app | Custom connector |
| Hermes | Terminal | config.yaml |
| OpenClaw | Terminal | CLI, openclaw.json |

### Cursor

Cursor reads ~/.cursor/mcp.json (global) and .cursor/mcp.json (project). Add one url entry; Cursor opens the sign-in on first use.

mcp.json, in ~/.cursor/mcp.json:
```json
{
  "mcpServers": {
    "kanbanmcp": {
      "url": "MCP_URL"
    }
  }
}
```

### Claude Code

Run claude mcp add --transport http, then claude mcp login from a shell, or /mcp in a terminal session.

The desktop app's Code tab has no /mcp menu, and a server added during a session only loads in a new one. In the desktop app, add it as a connector (the Desktop app steps above) and start a new session. In a terminal, run the two commands above, then start a new session.

CLI, in Terminal:
```
claude mcp add --transport http kanbanmcp MCP_URL
claude mcp login kanbanmcp
```

.mcp.json, in Project .mcp.json:
```json
{
  "mcpServers": {
    "kanbanmcp": {
      "type": "http",
      "url": "MCP_URL"
    }
  }
}
```

Desktop app, in the Code tab:
Server URL: MCP_URL
1. Click + next to the prompt box, then Connectors.
2. Choose Add custom connector and paste the server URL.
3. Pick Sign in now and Use Claude's published identity, then Add.
4. Click Connect, sign in to KanbanMCP and pick personas on the consent screen.
5. Start a new Code session.

### Claude Desktop

Claude Desktop and claude.ai add remote MCP as a custom connector. It registers itself and opens the sign-in.

UI only, nothing to write to disk.

Custom connector, in Settings → Connectors → Add custom connector:
Server URL: MCP_URL
1. Open Settings → Connectors → Add custom connector.
2. Paste the server URL.
3. Pick Sign in now and Use Claude's published identity (Claude registers itself).
4. Sign in to KanbanMCP and pick personas on the consent screen.

### Codex

Codex CLI, IDE extension and desktop share config.toml. Run codex mcp add, then codex mcp login. The desktop app needs Restart and the IDE extension needs Restart extension to see a new server.

CLI, in Terminal:
```
codex mcp add kanbanmcp --url MCP_URL
codex mcp login kanbanmcp
```

config.toml, in ~/.codex/config.toml:
```toml
[mcp_servers.kanbanmcp]
url = "MCP_URL"
```

### ChatGPT

ChatGPT connects to remote MCP in developer mode (Plus, Pro, Business, Enterprise, Edu on web). It registers via CIMD or DCR.

UI only, nothing to write to disk. Needs developer mode on your plan.

Developer-mode app, in Settings → Security and login → Developer mode, then Plugins → add:
Server URL: MCP_URL
1. Turn on developer mode.
2. Add a custom connector and paste the server URL; choose OAuth.
3. Scan tools, sign in to KanbanMCP, and pick personas on the consent screen.

### Grok Build

Grok Build reads config.toml. The OAuth browser flow runs on first use; tokens land in ~/.grok/mcp_credentials.json.

config.toml, in ~/.grok/config.toml:
```toml
[mcp_servers.kanbanmcp]
url = "MCP_URL"
```

CLI, in Terminal:
```
grok mcp add --transport http kanbanmcp MCP_URL
```

### Grok Bot

Grok Bot adds remote MCP through its plugins, set up in chat. OAuth sign-in follows.

UI only, nothing to write to disk.

In chat, in Grok Bot chat:
Server URL: MCP_URL
1. Ask Grok Bot to add a remote MCP plugin.
2. Paste the server URL when it asks.
3. Sign in to KanbanMCP and pick personas on the consent screen.

### Gemini CLI

Gemini CLI takes httpUrl in settings.json, or gemini mcp add. Run /mcp auth in a session to sign in.

The sign-in opens a browser on the same machine, so it does not work headless, over SSH or in a container.

CLI, in Terminal:
```
gemini mcp add --transport http kanbanmcp MCP_URL
```

settings.json, in ~/.gemini/settings.json:
```json
{
  "mcpServers": {
    "kanbanmcp": {
      "httpUrl": "MCP_URL"
    }
  }
}
```

### Antigravity

Antigravity reads mcp_config.json. The field is serverUrl, and the app ignores url.

mcp_config.json, in ~/.gemini/config/mcp_config.json:
```json
{
  "mcpServers": {
    "kanbanmcp": {
      "serverUrl": "MCP_URL"
    }
  }
}
```

### GitHub Copilot (VS Code)

VS Code uses a top-level servers key in .vscode/mcp.json. It tries DCR, then CIMD, then asks for a client id.

.vscode/mcp.json, in .vscode/mcp.json:
```json
{
  "servers": {
    "kanbanmcp": {
      "type": "http",
      "url": "MCP_URL"
    }
  }
}
```

.mcp.json, in Project .mcp.json:
```json
{
  "mcpServers": {
    "kanbanmcp": {
      "type": "http",
      "url": "MCP_URL"
    }
  }
}
```

### GitHub Copilot CLI

Copilot CLI reads ~/.copilot/mcp-config.json or copilot mcp add --transport http.

OAuth for manually added HTTP servers works in practice, but GitHub's how-to page documents only header auth.

mcp-config.json, in ~/.copilot/mcp-config.json:
```json
{
  "mcpServers": {
    "kanbanmcp": {
      "type": "http",
      "url": "MCP_URL",
      "tools": [
        "*"
      ]
    }
  }
}
```

CLI, in Terminal:
```
copilot mcp add --transport http kanbanmcp MCP_URL
```

### Devin Desktop (Windsurf)

Windsurf is now Devin Desktop. Cascade reads mcp_config.json with serverUrl and supports OAuth on every transport.

mcp_config.json, in ~/.codeium/windsurf/mcp_config.json:
```json
{
  "mcpServers": {
    "kanbanmcp": {
      "serverUrl": "MCP_URL"
    }
  }
}
```

### Devin CLI

Add with devin mcp add, then devin mcp login. Config can live in .devin/mcp_config.local.json.

CLI, in Terminal:
```
devin mcp add kanbanmcp MCP_URL
```

mcp_config.json, in ~/.config/devin/mcp_config.json:
```json
{
  "mcpServers": {
    "kanbanmcp": {
      "url": "MCP_URL"
    }
  }
}
```

### Devin

Admins add a custom MCP server with auth method OAuth. Callback is https://api.devin.ai/mcp/oauth/callback.

UI only, nothing to write to disk.

Custom server, in MCP Marketplace → Add custom MCP:
Server URL: MCP_URL
1. Add a custom MCP server and paste the URL.
2. Pick transport HTTP and auth method OAuth.
3. Authorize, and pick personas on the consent screen.

### Zed

Zed runs the MCP OAuth flow when a context_servers url carries no auth header.

settings.json, in ~/.config/zed/settings.json:
```json
{
  "context_servers": {
    "kanbanmcp": {
      "url": "MCP_URL"
    }
  }
}
```

### JetBrains Junie

Junie CLI lists OAuth servers as 'needs sign-in'; use the MCP Installation Assistant and Authorize.

Check the vendor docs for the config path. Sign in when the client asks.

mcp.json, in .junie/mcp/mcp.json:
```json
{
  "mcpServers": {
    "kanbanmcp": {
      "url": "MCP_URL"
    }
  }
}
```

### Amp

Amp keeps servers under the amp.mcpServers key. If it cannot self-register, use amp mcp oauth login with a client id.

settings.json, in ~/.config/amp/settings.json:
```json
{
  "amp.mcpServers": {
    "kanbanmcp": {
      "url": "MCP_URL"
    }
  }
}
```

### Kiro

Kiro reads mcp.json with mcpServers url entries and reconnects when you save the file. It tries DCR and opens the sign-in itself.

mcp.json, in ~/.kiro/settings/mcp.json:
```json
{
  "mcpServers": {
    "kanbanmcp": {
      "url": "MCP_URL"
    }
  }
}
```

### Warp

Warp shows an auth modal the first time an OAuth server starts and saves the credentials.

MCP server JSON, in Settings → Agents → MCP servers:
```json
{
  "kanbanmcp": {
    "url": "MCP_URL"
  }
}
```

### Mistral Le Chat

Le Chat adds remote MCP as a custom connector and supports OAuth 2.1 with DCR.

Needs an admin on your Mistral workspace. UI only, nothing to write to disk.

Custom connector, in Intelligence → Connectors → Add → Custom MCP Connector:
Server URL: MCP_URL
1. Add a Custom MCP Connector and paste the URL.
2. Choose OAuth.
3. Sign in to KanbanMCP and pick personas on the consent screen.

### Qwen Code

Qwen Code takes httpUrl (streamable HTTP). Qwen Code handles OAuth 2.0 on its own; qwen mcp add works too.

settings.json, in ~/.qwen/settings.json:
```json
{
  "mcpServers": {
    "kanbanmcp": {
      "httpUrl": "MCP_URL"
    }
  }
}
```

CLI, in Terminal:
```
qwen mcp add --transport http kanbanmcp MCP_URL
```

### OpenCode

OpenCode declares remote servers under mcp with type remote. Sign in with opencode mcp auth, or /mcps in the app.

opencode.json, in opencode.json:
```json
{
  "mcp": {
    "kanbanmcp": {
      "type": "remote",
      "url": "MCP_URL"
    }
  }
}
```

### Meta Muse Code

Muse Code reads settings.json and registers via DCR. muse mcp login works in a browser or headless.

settings.json, in ~/.config/muse/settings.json:
```json
{
  "schema_version": 1,
  "mcp_servers": {
    "kanbanmcp": {
      "transport": "streamable_http",
      "url": "MCP_URL"
    }
  }
}
```

### Cline

Cline needs type streamableHttp (without it the entry is legacy SSE). Use the Authenticate button for OAuth 2.1 with PKCE.

cline_mcp_settings.json, in Cline → MCP Servers → Configure, or ~/.cline/mcp.json:
```json
{
  "mcpServers": {
    "kanbanmcp": {
      "type": "streamableHttp",
      "url": "MCP_URL"
    }
  }
}
```

### Goose

Goose does the browser OAuth flow on an auth challenge using DCR or CIMD. Goose does not take a manually supplied client id.

config.yaml, in ~/.config/goose/config.yaml:
```yaml
extensions:
  kanbanmcp:
    enabled: true
    type: streamable_http
    name: kanbanmcp
    uri: MCP_URL
    timeout: 300
```

### LibreChat

LibreChat reads librechat.yaml (restart after editing). Register its callback {DOMAIN_SERVER}/api/mcp/<server>/oauth/callback with the provider.

librechat.yaml, in librechat.yaml → mcpServers:
```yaml
mcpServers:
  kanbanmcp:
    type: streamable-http
    url: MCP_URL
```

### Open WebUI

Open WebUI 0.6.31+ adds MCP under Admin → Settings → Integrations → External Tool Servers. Streamable HTTP only.

UI only, nothing to write to disk.

External tool server, in Admin → Settings → Integrations → External Tool Servers:
Server URL: MCP_URL
1. Add a server; set Type to MCP (Streamable HTTP).
2. Paste the URL and choose OAuth 2.1.
3. Sign in to KanbanMCP and pick personas on the consent screen.

### Replit

Add the URL and use Test & save; it walks through the OAuth flow.

UI only, nothing to write to disk.

MCP server, in replit.com/integrations → MCP Servers → Add:
Server URL: MCP_URL
1. Add an MCP server and paste the URL.
2. Test & save to start sign-in.
3. Pick personas on the consent screen.

### Lovable

Lovable's custom connector uses OAuth by default (Add & authorize). It is a personal connector.

UI only, nothing to write to disk.

Custom connector, in Connectors → Add custom MCP server:
Server URL: MCP_URL
1. Add a custom MCP server and paste the URL.
2. Keep OAuth, then Add & authorize.
3. Pick personas on the consent screen.

### Perplexity

Perplexity (Pro and up) adds remote MCP as a custom connector. Use OAuth.

UI only, nothing to write to disk. The Mac app supports local servers only.

Custom connector, in Account settings → Connectors → Custom connector → Remote:
Server URL: MCP_URL
1. Add a custom remote connector and paste the URL.
2. Choose OAuth.
3. Sign in to KanbanMCP and pick personas on the consent screen.

### Hermes

Hermes uses YAML under mcp_servers, not mcp.json. Run hermes mcp login from a separate terminal, then /reload-mcp in the session.

config.yaml, in ~/.hermes/config.yaml:
```yaml
mcp_servers:
  kanbanmcp:
    url: "MCP_URL"
    auth: oauth
```

### OpenClaw

OpenClaw (formerly Clawdbot and Moltbot) keeps remote servers under mcp.servers in ~/.openclaw/openclaw.json. Set transport streamable-http and auth oauth, then run openclaw mcp login.

Save the server with auth oauth or OpenClaw will not sign in. With no transport it falls back to SSE, so keep transport set.

CLI, in Terminal:
```
openclaw mcp set kanbanmcp '{"url":"MCP_URL","transport":"streamable-http","auth":"oauth"}'
openclaw mcp login kanbanmcp
```

openclaw.json, in ~/.openclaw/openclaw.json:
```json
{
  "mcp": {
    "servers": {
      "kanbanmcp": {
        "url": "MCP_URL",
        "transport": "streamable-http",
        "auth": "oauth"
      }
    }
  }
}
```

## Related

- https://kanbanmcp.com/agent/kanbanmcp_connect.md
- https://kanbanmcp.com/agent/kanbanmcp_setup.md
- https://kanbanmcp.com/agent/kanbanmcp_work.md
- https://kanbanmcp.com/agent/kanbanmcp_loops.md
- https://kanbanmcp.com/agent/kanbanmcp_placement.md
- https://kanbanmcp.com/agent/kanbanmcp_context.md
- https://kanbanmcp.com/agent/kanbanmcp_tools.md
- https://kanbanmcp.com/agent/kanbanmcp_rule.md
- https://kanbanmcp.com/agent/kanbanmcp_manual.md
- https://kanbanmcp.com/agent/kanbanmcp_update.md
- https://kanbanmcp.com/agent/kanbanmcp_index.md
