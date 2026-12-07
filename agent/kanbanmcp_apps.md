# Add KanbanMCP to your app, exactly

For an AI agent. Revision 9a029516. These documents change; fetch the page again if something here no longer matches what you see.

Find your app, replace MCP_URL with the MCP URL, and add it as a remote MCP server named `kanbanmcp`. If your app is not here, use the shape in `https://kanbanmcp.com/agent/kanbanmcp_connect.md` and your app's own MCP documentation. The sign-in is always OAuth in the browser: there is no token to paste.

| App | Kind | Entry |
|---|---|---|
| Cursor | Editor | mcp.json |
| Claude Code | Terminal | CLI, .mcp.json, Desktop app |
| Claude Desktop | Chat app | Custom connector |
| Codex | Terminal | CLI, config.toml |
| ChatGPT | Chat app | Custom MCP server |
| Grok Build | Terminal | config.toml, CLI |
| Grok Bot | Chat app | Custom connector |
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
| Kilo Code | Editor | kilo.jsonc |
| Crush | Terminal | crush.json |
| Factory Droid | Terminal | CLI, mcp.json |
| Kimi CLI | Terminal | CLI, mcp.json |
| OpenHands | Hosted builder | Custom server |
| Visual Studio | Editor | .mcp.json, Chat |
| Android Studio | Editor | mcp.json |
| Docker Agent | Terminal | Agent YAML |
| Raycast | Chat app | Install MCP Server |
| Dify | Hosted builder | MCP server |
| Microsoft Copilot Studio | Hosted builder | MCP onboarding wizard |
| nanobot | Self-hosted | config.json, Apps → MCP |
| Poke | Chat app | Integration, CLI |

### Cursor

Cursor is now the Grok Build desktop app. It reads ~/.cursor/mcp.json (global) and .cursor/mcp.json (project). Add one url entry; it opens the sign-in on first use.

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
3. Confirm the sign-in method, then click Add.
4. Click Connect, sign in to KanbanMCP and pick personas on the consent screen.
5. Start a new Code session.

### Claude Desktop

Claude Desktop and claude.ai add remote MCP as a custom connector. It registers itself and opens the sign-in.

UI only, nothing to write to disk.

Custom connector, in Customize → Connectors → Add custom connector:
Server URL: MCP_URL
1. Open Customize → Connectors.
2. Click + Add, then Add custom connector.
3. Paste the server URL, click Continue and check the name.
4. Confirm the sign-in method, then click Add.
5. Click Connect, sign in to KanbanMCP and pick personas on the consent screen.

### Codex

Codex CLI, IDE extension and desktop share config.toml. Run codex mcp add, then codex mcp login. The desktop app needs Restart and the IDE extension needs Restart extension to see a new server. There, select Authenticate when it asks.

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

ChatGPT on the web adds a remote MCP server as a custom MCP server under Plugins. It registers via CIMD or DCR.

UI only, nothing to write to disk. Full access needs a ChatGPT Business, Enterprise or Edu plan. ChatGPT Pro can only read and fetch.

Custom MCP server, in Plugins → + → Add custom MCP server:
Server URL: MCP_URL
1. Open Plugins, select the plus button, then Add custom MCP server.
2. Enter a name and paste the server URL.
3. Choose OAuth for authentication.
4. Review the warning, select Create as a plugin, then install it.
5. Sign in to KanbanMCP and pick personas on the consent screen.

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

Grok Bot adds a remote MCP server as a custom connector in Connect apps. It signs in with OAuth in your browser.

UI only, nothing to write to disk.

Custom connector, in Connect apps → Add a custom connector:
Server URL: MCP_URL
1. Open Connect apps and choose Add a custom connector.
2. Enter a name, pick Remote HTTPS and paste the server URL. Leave the headers and Client ID empty.
3. Choose Add plugin, then Authenticate in the browser.
4. Sign in to KanbanMCP and pick personas on the consent screen.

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

Antigravity reads mcp_config.json. Use serverUrl. The field url also works, but httpUrl does not.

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

OpenCode declares remote servers under mcp.servers with type remote. Sign in with opencode mcp auth, or /mcps in the app.

opencode.json, in opencode.json:
```json
{
  "mcp": {
    "servers": {
      "kanbanmcp": {
        "type": "remote",
        "url": "MCP_URL"
      }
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
1. Under External Tool Servers, click + Add Connection.
2. Set Type to MCP (Streamable HTTP) and paste the URL.
3. Choose OAuth 2.1 as the auth type.
4. Sign in to KanbanMCP and pick personas on the consent screen.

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

### Kilo Code

Kilo Code declares remote servers under mcp with type remote. It starts the OAuth sign-in on its own when the server supports it.

If the server shows needs_auth, click the notice in the extension to sign in.

kilo.jsonc, in ~/.config/kilo/kilo.jsonc:
```json
{
  "mcp": {
    "kanbanmcp": {
      "type": "remote",
      "url": "MCP_URL",
      "enabled": true
    }
  }
}
```

### Crush

Crush reads servers under mcp. Set type http and oauth true. Crush registers itself when you give it no client id.

The docs name the files crush.json and crushrc but give no folder. Put the file where Crush reads its config.

crush.json, in crush.json:
```json
{
  "mcp": {
    "kanbanmcp": {
      "type": "http",
      "url": "MCP_URL",
      "oauth": true
    }
  }
}
```

### Factory Droid

Add the server with droid mcp add and type http. Run droid mcp auth, or /mcp in a session, to sign in in the browser.

CLI, in Terminal:
```
droid mcp add kanbanmcp MCP_URL --type http
droid mcp auth
```

mcp.json, in ~/.factory/mcp.json:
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

### Kimi CLI

Add the server with kimi mcp add, transport http and auth oauth. Then run kimi mcp auth to sign in.

CLI, in Terminal:
```
kimi mcp add --transport http --auth oauth kanbanmcp MCP_URL
kimi mcp auth kanbanmcp
```

mcp.json, in ~/.kimi/mcp.json:
```json
{
  "mcpServers": {
    "kanbanmcp": {
      "url": "MCP_URL"
    }
  }
}
```

### OpenHands

OpenHands adds a remote MCP server in its settings. Pick SHTTP and set Authentication to OAuth. A browser window opens the first time the agent uses the server.

UI only, nothing to write to disk. The sign-in needs a person at a browser, so it does not suit fully automated runs.

Custom server, in Customize → MCP Servers → Add custom server:
Server URL: MCP_URL
1. Choose Add custom server and select SHTTP.
2. Enter a name and paste the server URL.
3. Set Authentication to OAuth and leave the client fields empty.
4. Test the server, then save it.
5. Sign in to KanbanMCP and pick personas on the consent screen the first time the agent uses it.

### Visual Studio

Visual Studio 2026 and 2022 17.14 add remote MCP servers to GitHub Copilot agent mode. Save a url entry in .mcp.json, then use Manage Authentication in CodeLens to sign in.

If you do not see CodeLens, turn it on under Tools → Options → Text Editor → CodeLens.

.mcp.json, in %USERPROFILE%\.mcp.json:
```json
{
  "servers": {
    "kanbanmcp": {
      "url": "MCP_URL"
    }
  }
}
```

Chat, in Copilot chat → Agent mode:
Server URL: MCP_URL
1. Switch the chat pane to Agent mode and open Tools.
2. Select the plus button, then Add custom MCP server.
3. Enter a name and paste the server URL.
4. Sign in to KanbanMCP and pick personas on the consent screen.

### Android Studio

Android Studio reads mcpServers in mcp.json. Use httpUrl for Streamable HTTP. Select Start Login when Android Studio asks for it.

The docs say OAuth login does not work with some MCP servers. If Start Login fails, tell us which version you use.

mcp.json, in Settings → Tools → AI → MCP Servers → Add via JSON:
```json
{
  "mcpServers": {
    "kanbanmcp": {
      "httpUrl": "MCP_URL"
    }
  }
}
```

### Docker Agent

Docker Agent adds a remote MCP server as a toolset in the agent YAML file. Set transport_type to streamable. Docker Agent opens the browser to sign in and caches the tokens.

Agent YAML, in Your agent's YAML file:
```yaml
toolsets:
  - type: mcp
    remote:
      url: "MCP_URL"
      transport_type: streamable
```

### Raycast

Raycast adds a remote MCP server with the Install MCP Server command. Pick HTTP, paste the URL and use Sign In. Raycast registers itself.

UI only, nothing to write to disk. Raycast lists MCP as a Pro feature.

Install MCP Server, in Raycast → Install MCP Server:
Server URL: MCP_URL
1. Run the Install MCP Server command, or choose Install New Server in Manage MCP Servers.
2. Enter a name, select HTTP as the transport and paste the server URL.
3. Press Install MCP Server.
4. Click Sign In, sign in to KanbanMCP and pick personas on the consent screen.

### Dify

Dify adds a remote MCP server in its tools settings. Dynamic Client Registration is on by default, so Dify registers itself and asks you to sign in.

UI only, nothing to write to disk. Dify supports only servers with HTTP transport.

MCP server, in Integrations → Tools → MCP:
Server URL: MCP_URL
1. Open Integrations → Tools and select the MCP tab.
2. Add a server. Enter the server URL, a name and a unique server identifier.
3. Keep Dynamic Client Registration on.
4. Sign in to KanbanMCP and pick personas on the consent screen.

### Microsoft Copilot Studio

Copilot Studio adds a remote MCP server as a tool with its onboarding wizard. Choose OAuth 2.0 with Dynamic discovery. Copilot Studio supports Streamable HTTP only.

UI only, nothing to write to disk.

MCP onboarding wizard, in Agent → Tools → Add a tool → New tool → Model Context Protocol:
Server URL: MCP_URL
1. Open your agent, go to Tools, select Add a tool, then New tool, then Model Context Protocol.
2. Enter a server name, a short description and the server URL.
3. Select OAuth 2.0 as the authentication type and choose Dynamic discovery, then Create.
4. Sign in to KanbanMCP when asked and pick personas on the consent screen.
5. Select Add to agent.

### nanobot

nanobot keeps remote servers under tools.mcpServers in config.json. Set type streamableHttp and auth oauth, then click Connect in Apps to sign in.

config.json, in ~/.nanobot/config.json:
```json
{
  "tools": {
    "mcpServers": {
      "kanbanmcp": {
        "type": "streamableHttp",
        "url": "MCP_URL",
        "auth": "oauth"
      }
    }
  }
}
```

Apps → MCP, in WebUI → Apps → MCP:
Server URL: MCP_URL
1. Open Apps → MCP and select Add MCP server.
2. Pick Custom, select HTTP and paste the server URL.
3. Set Authentication to OAuth and save.
4. Select Connect, sign in to KanbanMCP and pick personas on the consent screen.

### Poke

Poke adds an MCP server on its integrations page or with its CLI. Servers that support Dynamic Client Registration work on their own.

The Poke docs do not name the MCP transport. Leave the API key empty.

Integration, in poke.com/integrations/new:
Server URL: MCP_URL
1. Open poke.com/integrations/new.
2. Enter a name and paste the server URL. Leave the API key empty.
3. Click Create Integration.
4. Sign in to KanbanMCP and pick personas on the consent screen.

CLI, in Terminal:
```
npx poke@latest mcp add MCP_URL -n "kanbanmcp"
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
