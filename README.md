<p align="center"><img src="assets/foodzapp.png" width="96" height="96" alt="FoodZapp"></p>

# FoodZapp MCP

Order food from participating UAE restaurants inside your AI assistant: find restaurants and dishes, read menus, build a cart, check out and track your FoodZapp orders.

FoodZapp is one remote MCP server. Every client below connects to the same address:

```
https://mcp.fzorders.com/mcp
```

- **Transport:** Streamable HTTP. Nothing to download, no API key, no header.
- **Sign-in:** OAuth in your browser, with your phone number on fzorders.com. In ChatGPT and Claude (web, Desktop, mobile) you can browse restaurants and menus without an account and sign in only to use a delivery address, save a cart or order. Agents that run on your computer (Claude Code, Codex, Cursor, Gemini CLI and the rest) sign in before the first search. The sign-in lasts 90 days.
- **Server name:** the commands below name it `fzorders`. The Claude Code plugin and the Gemini/Antigravity extension in this repo name it `foodzapp`. Use one route per app, not both, or you get the tools twice.

FoodZapp is operated by Spryntz Technologies L.L.C., Dubai. Support: support@foodzapp.com. [Privacy](https://fzorders.com/privacy) · [Terms](https://fzorders.com/terms)

## One click

[![Add to Cursor](https://cursor.com/deeplink/mcp-install-dark.svg)](https://cursor.com/install-mcp?name=fzorders&config=eyJ1cmwiOiJodHRwczovL21jcC5mem9yZGVycy5jb20vbWNwIn0%3D)
[![Add to VS Code](https://img.shields.io/badge/VS_Code-Add_FoodZapp-0098FF?logo=visualstudiocode&logoColor=white)](https://vscode.dev/redirect?url=vscode%3Amcp%2Finstall%3F%257B%2522name%2522%253A%2522fzorders%2522%252C%2522type%2522%253A%2522http%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fmcp.fzorders.com%252Fmcp%2522%257D)
[![Add to VS Code Insiders](https://img.shields.io/badge/VS_Code_Insiders-Add_FoodZapp-24bfa5?logo=visualstudiocode&logoColor=white)](https://vscode.dev/redirect?url=vscode-insiders%3Amcp%2Finstall%3F%257B%2522name%2522%253A%2522fzorders%2522%252C%2522type%2522%253A%2522http%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fmcp.fzorders.com%252Fmcp%2522%257D)
[![Add to Kiro](https://kiro.dev/images/add-to-kiro.svg)](https://kiro.dev/launch/mcp/add?name=fzorders&config=%7B%22url%22%3A%22https%3A%2F%2Fmcp.fzorders.com%2Fmcp%22%7D)
[Add to Claude](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=FoodZapp&connectorUrl=https%3A%2F%2Fmcp.fzorders.com%2Fmcp)

Each link opens the app's own "add server" screen with FoodZapp filled in; the app asks you to confirm. GitHub does not open app links such as `cursor://`, `lmstudio://` or `goose://`, so this page uses each vendor's web redirect. The LM Studio and Goose links are on [mcp.fzorders.com/guide/install](https://mcp.fzorders.com/guide/install).

## Ask your agent to install it

Paste one message into the agent and it installs FoodZapp itself, then checks it. Each prompt names the exact command or file. The agent may ask you to approve the command.

**Any agent:**

```
Install the FoodZapp MCP server for me. It is a remote Streamable HTTP MCP server at https://mcp.fzorders.com/mcp with server name fzorders and no API key or header: it signs in with OAuth in my browser. Use your own "mcp add" command if you have one; otherwise add it to your user-level MCP config file and keep every existing entry. Steps for each app: https://github.com/fzorders/foodzapp-mcp#readme. Then tell me how to sign in, and call the FoodZapp find_restaurant tool with area "Al Karama" to confirm it works. If your tools only load after a restart, tell me to restart you and ask "Find restaurants in Al Karama on FoodZapp".
```

| Agent | Paste this |
|---|---|
| Claude Code | `Run: claude mcp add --scope user --transport http fzorders https://mcp.fzorders.com/mcp — then tell me to run /mcp, choose fzorders and sign in. After that, call the fzorders find_restaurant tool with area "Al Karama" to confirm it works.` |
| Codex | `Run: codex mcp add fzorders --url https://mcp.fzorders.com/mcp — then run: codex mcp login fzorders (it opens my browser to sign in). Then tell me to restart Codex and ask "Find restaurants in Al Karama on FoodZapp".` |
| Gemini CLI | `Run: gemini mcp add --scope user --transport http fzorders https://mcp.fzorders.com/mcp — then tell me to run /mcp auth fzorders to sign in. After that, call the fzorders find_restaurant tool with area "Al Karama" to confirm it works.` |
| Antigravity | `Run: agy mcp add fzorders https://mcp.fzorders.com/mcp — then call the fzorders find_restaurant tool with area "Al Karama"; it opens FoodZapp sign-in in my browser the first time. If the tool is not loaded yet, tell me to restart and ask again.` |
| Kiro | `Run: kiro-cli mcp add --scope global --name fzorders --url https://mcp.fzorders.com/mcp — if kiro-cli is not installed, add "fzorders": {"url": "https://mcp.fzorders.com/mcp"} under "mcpServers" in ~/.kiro/settings/mcp.json, keeping every existing entry. Then call the fzorders find_restaurant tool with area "Al Karama" and sign in when asked.` |
| Qwen Code | `Run: qwen mcp add --scope user --transport http fzorders https://mcp.fzorders.com/mcp — then tell me to restart Qwen Code, sign in when asked (the browser returns to localhost:7777), and ask "Find restaurants in Al Karama on FoodZapp".` |
| Kimi CLI | `Run: kimi mcp add --transport http --auth oauth fzorders https://mcp.fzorders.com/mcp — then run: kimi mcp auth fzorders (it opens my browser to sign in). Then call the fzorders find_restaurant tool with area "Al Karama" to confirm it works.` |
| Qoder | `Add this to your MCP servers (Qoder Settings › MCP › My Servers › + Add): {"mcpServers": {"fzorders": {"url": "https://mcp.fzorders.com/mcp"}}}. If you cannot change your own settings, give me that JSON and the steps. Then call the fzorders find_restaurant tool with area "Al Karama" and sign in when asked.` |
| Cursor agent | `Add "fzorders": {"url": "https://mcp.fzorders.com/mcp"} under "mcpServers" in ~/.cursor/mcp.json, creating the file if needed and keeping every existing entry. Then tell me to enable fzorders in Settings › Tools & MCP and sign in, and ask "Find restaurants in Al Karama on FoodZapp".` |
| GitHub Copilot (VS Code agent) | `Run: code --add-mcp '{"name":"fzorders","type":"http","url":"https://mcp.fzorders.com/mcp"}' — then tell me to start fzorders from the MCP servers list, sign in, and ask "Find restaurants in Al Karama on FoodZapp".` |
| Cline | `Run: cline mcp add fzorders https://mcp.fzorders.com/mcp --transport http --yes — if the cline CLI is not installed, add "fzorders": {"type": "streamableHttp", "url": "https://mcp.fzorders.com/mcp"} under "mcpServers" in cline_mcp_settings.json (MCP Servers › Configure). Then call the fzorders find_restaurant tool with area "Al Karama" and sign in when asked.` |
| Kilo Code | `Add "fzorders": {"type": "remote", "url": "https://mcp.fzorders.com/mcp"} under "mcp" in ~/.config/kilo/kilo.jsonc (or kilo.json), keeping every existing entry. Then call the fzorders find_restaurant tool with area "Al Karama" and sign in when asked.` |
| Roo Code | `Add "fzorders": {"type": "streamable-http", "url": "https://mcp.fzorders.com/mcp"} under "mcpServers" in your global mcp_settings.json (Edit Global MCP), keeping every existing entry. Then call the fzorders find_restaurant tool with area "Al Karama".` |
| Goose | `Add an extension with key fzorders under "extensions:" in ~/.config/goose/config.yaml, keeping every existing one: name FoodZapp, type streamable_http, enabled true, timeout 300, uri https://mcp.fzorders.com/mcp — then tell me to restart goose, sign in when the browser opens, and ask "Find restaurants in Al Karama on FoodZapp".` |
| OpenCode | `Run: opencode mcp add fzorders --url https://mcp.fzorders.com/mcp --global — then run: opencode mcp auth fzorders (it opens my browser to sign in). Then call the fzorders find_restaurant tool with area "Al Karama" to confirm it works.` |
| Devin CLI | `Run: devin mcp add fzorders https://mcp.fzorders.com/mcp -s user — then run: devin mcp login fzorders. Then call the fzorders find_restaurant tool with area "Al Karama" to confirm it works.` |

Chat apps (claude.ai, ChatGPT, the Gemini app) cannot change their own settings: a message there cannot install FoodZapp. Use the steps below.

## Every client

Marked **unverified**: the vendor's docs do not show this step for a remote server with OAuth, so it is our best reading, not a documented path.

### Claude (claude.ai, Desktop, mobile)

[Add to Claude](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=FoodZapp&connectorUrl=https%3A%2F%2Fmcp.fzorders.com%2Fmcp), or **Settings › Connectors › Add custom connector** and paste the address. The connector belongs to your account and works on web, Desktop and mobile. In a chat, check it is on under **+ › Connectors**. Free plans allow one custom connector.

### Claude Code

Plugin (adds the server and the `order-food` skill):

```
/plugin marketplace add fzorders/foodzapp-mcp
/plugin install foodzapp@foodzapp
```

Or the server alone: `claude mcp add --scope user --transport http fzorders https://mcp.fzorders.com/mcp`, then `/mcp` to sign in.

### ChatGPT

- **After FoodZapp is in the ChatGPT plugin directory:** open its listing, install it, then type `@FoodZapp` in a chat. Checkout opens on fzorders.com; ChatGPT never places the order.
- **Before that:** only a Business, Enterprise or Edu workspace on chatgpt.com (web) can add it: **Plugins › + › Add custom MCP server**, paste the address, choose OAuth, then **Create as a plugin** and install it.
- **What cannot be done:** no message, prompt or link installs a plugin in ChatGPT. A ChatGPT chat cannot change its own settings, and OpenAI documents no link that pre-fills a custom MCP server. The closest one-tap path is the published listing's own link (`https://chatgpt.com/plugins/<listing id>`), which opens the install page; it exists only once FoodZapp is published.

### Codex (CLI, IDE extension, app)

`codex mcp add fzorders --url https://mcp.fzorders.com/mcp`, then `codex mcp login fzorders`. It writes `[mcp_servers.fzorders]` to `~/.codex/config.toml`, which the CLI, IDE extension and app share.

### Gemini CLI

Extension (adds the server, the `order-food` skill and a short context file):

```
gemini extensions install https://github.com/fzorders/foodzapp-mcp
```

Or the server alone: `gemini mcp add --scope user --transport http fzorders https://mcp.fzorders.com/mcp`. Sign in with `/mcp auth fzorders`. Gemini CLI was replaced by Antigravity CLI on 18 June 2026 for free and Google AI Pro/Ultra users.

### Antigravity (IDE and `agy` CLI)

`agy mcp add fzorders https://mcp.fzorders.com/mcp`. Or install this repo as a plugin, with its skill: `git clone https://github.com/fzorders/foodzapp-mcp && agy plugin install ./foodzapp-mcp`. Already have the Gemini extension? `agy plugin import gemini`. Antigravity signs in through `https://antigravity.google/oauth-callback`, which FoodZapp accepts.

### Gemini app (gemini.google.com)

[Add to Gemini](https://gemini.google.com/customize/connectors?mcp_url=https%3A%2F%2Fmcp.fzorders.com%2Fmcp) on a computer, or **Customise › Connectors › Custom** and paste the address. Press **Next**, then **Connect**, then pick it with `@` in a chat. Google limits custom apps to personal accounts, 18+, in the US, in English, added on the web. Those are Google's published limits; an account that cannot add custom apps does not see **Custom**.

### Cursor

The **Add to Cursor** button above, or add to `~/.cursor/mcp.json`:

```json
{ "mcpServers": { "fzorders": { "url": "https://mcp.fzorders.com/mcp" } } }
```

Enable it in **Settings › Tools & MCP**; Cursor opens sign-in on the first tool call. Cursor's MCP docs now live at docs.grok.com (Grok Build); the `cursor://` install links and `~/.cursor/mcp.json` are what those pages document.

### VS Code and GitHub Copilot

The **Add to VS Code** button above, or `code --add-mcp '{"name":"fzorders","type":"http","url":"https://mcp.fzorders.com/mcp"}'`, or **MCP: Add Server › HTTP**. For the portable Copilot file (`~/.copilot/mcp-config.json`):

```json
{ "mcpServers": { "fzorders": { "type": "http", "url": "https://mcp.fzorders.com/mcp", "tools": ["*"] } } }
```

### Visual Studio

Add to `%USERPROFILE%\.mcp.json`, then choose **Manage Authentication** in the CodeLens above it:

```json
{ "servers": { "fzorders": { "url": "https://mcp.fzorders.com/mcp" } } }
```

Or in Copilot Chat (Agent mode): **Tools › + › Add custom MCP server**. The callback Visual Studio uses is not documented: **unverified**.

### JetBrains AI Assistant

**Settings › Tools › AI Assistant › Model Context Protocol (MCP) › Add**, choose HTTP and paste `{"mcpServers": {"fzorders": {"url": "https://mcp.fzorders.com/mcp"}}}`. JetBrains documents Streamable HTTP but not OAuth sign-in for remote servers: **unverified**.

### Windsurf (now Devin Desktop)

Windsurf's docs redirect to Devin Desktop, which supports Streamable HTTP and OAuth for remote servers. Add it on the **Customize** page, or in `~/.config/devin/mcp_config.json`: `{"mcpServers": {"fzorders": {"url": "https://mcp.fzorders.com/mcp", "transport": "http"}}}`, then choose **Authenticate**. The desktop config format is taken from the Devin CLI page: **unverified** for the desktop app.

### Devin CLI

`devin mcp add fzorders https://mcp.fzorders.com/mcp -s user`, then `devin mcp login fzorders`.

### Zed

**Settings › AI › MCP Servers › Add Remote Server**, or in `settings.json`:

```json
{ "context_servers": { "fzorders": { "url": "https://mcp.fzorders.com/mcp" } } }
```

Zed runs the standard MCP OAuth flow when the server asks for sign-in.

### Cline

**MCP Servers › Remote Servers**: name `fzorders`, the address, transport **Streamable HTTP**. Or `cline mcp add fzorders https://mcp.fzorders.com/mcp --transport http`. In `cline_mcp_settings.json` set `"type": "streamableHttp"`; without it Cline uses the old SSE transport.

### Kilo Code

In `~/.config/kilo/kilo.jsonc`:

```json
{ "mcp": { "fzorders": { "type": "remote", "url": "https://mcp.fzorders.com/mcp" } } }
```

Kilo starts OAuth when it connects.

### Roo Code

In the global `mcp_settings.json` (**Edit Global MCP**) or a project's `.roo/mcp.json`:

```json
{ "mcpServers": { "fzorders": { "type": "streamable-http", "url": "https://mcp.fzorders.com/mcp" } } }
```

Roo's docs do not mention OAuth for remote servers: **unverified**.

### Continue

Add `.continue/mcpServers/fzorders.yaml`:

```yaml
name: FoodZapp
version: 0.0.1
schema: v1
mcpServers:
  - name: fzorders
    type: streamable-http
    url: https://mcp.fzorders.com/mcp
```

Continue's docs do not describe OAuth; its source registers `http://localhost:3000` as the callback, which FoodZapp accepts: **unverified** in docs.

### Kiro (IDE and CLI)

The **Add to Kiro** button above, or `kiro-cli mcp add --scope global --name fzorders --url https://mcp.fzorders.com/mcp`, or `~/.kiro/settings/mcp.json`:

```json
{ "mcpServers": { "fzorders": { "url": "https://mcp.fzorders.com/mcp" } } }
```

### Qoder

**Qoder Settings › MCP › My Servers › + Add**, then paste `{"mcpServers": {"fzorders": {"url": "https://mcp.fzorders.com/mcp"}}}`. Qoder detects Streamable HTTP. Its docs do not show OAuth or a `qodercli` command for a remote server: **unverified**.

### Kimi CLI

`kimi mcp add --transport http --auth oauth fzorders https://mcp.fzorders.com/mcp`, then `kimi mcp auth fzorders`. Config: `~/.kimi/mcp.json`.

### Qwen Code

`qwen mcp add --scope user --transport http fzorders https://mcp.fzorders.com/mcp` (writes `httpUrl` to `~/.qwen/settings.json`). The sign-in returns to `http://localhost:7777/oauth/callback`.

### Goose

`goose configure › Add Extension › Remote Extension (Streamable HTTP)`, or in `~/.config/goose/config.yaml`:

```yaml
extensions:
  fzorders:
    name: FoodZapp
    type: streamable_http
    uri: https://mcp.fzorders.com/mcp
    enabled: true
    timeout: 300
```

Goose registers itself (CIMD or dynamic registration) and signs in through `127.0.0.1`.

### OpenCode

`opencode mcp add fzorders --url https://mcp.fzorders.com/mcp --global`, then `opencode mcp auth fzorders` (or `/mcps`).

### Warp

**Settings › Agents › MCP servers › + Add**, then paste `{"fzorders": {"url": "https://mcp.fzorders.com/mcp"}}`. Warp opens the browser sign-in when the server starts.

### LM Studio

Use the **Add to LM Studio** link on [mcp.fzorders.com/guide/install](https://mcp.fzorders.com/guide/install), or add `"fzorders": {"url": "https://mcp.fzorders.com/mcp"}` under `"mcpServers"` in LM Studio's `mcp.json`. LM Studio's docs do not mention OAuth: **unverified**.

### Amazon Q Developer

IDE: the **tools** icon in Q chat › **+** › transport `http` › URL. Q opens a browser page to authorize. CLI: add `{"mcpServers": {"fzorders": {"type": "http", "url": "https://mcp.fzorders.com/mcp"}}}` to your agent file, then `/mcp` to sign in.

### Trae

**Settings › MCP › Add Manually**, then paste `{"mcpServers": {"fzorders": {"url": "https://mcp.fzorders.com/mcp"}}}`. Trae's official page did not load for us and third-party guides disagree on the format; no source shows OAuth: **unverified**.

### No remote OAuth?

If your client cannot connect to a remote HTTP server with OAuth, it cannot use FoodZapp. No vendor above documents a local proxy such as `mcp-remote` for this, so we do not recommend one.

## What this repo is

One folder, two package formats, real files only:

- **Claude Code marketplace and plugin:** `.claude-plugin/marketplace.json`, `.claude-plugin/plugin.json`, `.mcp.json`, `skills/order-food/SKILL.md`.
- **Gemini CLI extension and Antigravity plugin:** `gemini-extension.json` and `GEMINI.md`; they use the same `skills/order-food/SKILL.md`.

Nothing here holds a key, token or password: every client signs in with OAuth against the server.

## Remove it

Run your client's remove command, for example `claude mcp remove fzorders`, `codex mcp remove fzorders`, `gemini extensions uninstall foodzapp` or `agy mcp remove fzorders`. To end the sign-in itself, sign out of FoodZapp; every linked assistant loses access.
