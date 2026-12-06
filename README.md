# Granite Manager for AI apps

Connect your AI app to [Granite Manager](https://granite-manager.com), the CRM
for countertop and stone fabricators. The app can then look up and work with
your deals, customers, quotes, schedule, invoices and stones, as you.

**No API key.** Every app below signs you in: a Granite Manager page opens,
you sign in (if you aren't already) and press **Allow**. That's it. The app
stays connected until you disconnect it in **My Account › AI apps**.

The server address, if an app asks for one:

```
https://api.granite-manager.com/v1/mcp
```

## Claude Code

In Claude Code, paste these one at a time:

```
/plugin marketplace add Granite-manager/granite-manager-ai
/plugin install granite-manager@granite-manager
```

Then type `/mcp`, pick **granite-manager**, choose **Authenticate**, and press
**Allow** on the page that opens.

## Gemini CLI

```
gemini extensions install https://github.com/Granite-manager/granite-manager-ai
```

Start `gemini`, run `/mcp auth granite-manager`, and press **Allow** on the
page that opens.

## Grok

On grok.com: **Connectors** › **New connector** › **Custom**. Paste the server
address, then press **Allow** on the page that opens.

## Muse

**Connectors** › **Add custom connector** (or ask Muse to add a connector).
Paste the server address, then press **Allow** on the page that opens.

## ChatGPT

**Settings** › **Apps & Connectors** › **Create**. Paste the server address,
choose **OAuth**, then press **Allow** on the page that opens.

## Claude (web and desktop)

**Settings** › **Connectors** › **Add custom connector**. Paste the server
address, then press **Allow** on the page that opens.

## Cursor

Add this to `~/.cursor/mcp.json` (or use **Add to Cursor** in Granite Manager's
**My Account › AI apps**), then click **Connect** in **Cursor Settings › MCP**:

```json
{
  "mcpServers": {
    "granite-manager": { "url": "https://api.granite-manager.com/v1/mcp" }
  }
}
```

## Any other app

Any app that supports remote MCP servers with sign-in (OAuth) works the same
way: add the server address and press **Allow**.

## Grok Build

```
/plugin install granite-manager@xai-official
```

Then sign in when Grok Build asks, and press **Allow**.

## Disconnecting

**My Account › AI apps › Connected apps › Disconnect.** The app stops working
with your account at once.

## What the plugin contains

- One remote MCP server, `https://api.granite-manager.com/v1/mcp` (Streamable
  HTTP). It is the only network endpoint. Sign-in is OAuth 2.1 with PKCE
  (discovery at `/.well-known/oauth-protected-resource`); no credentials are
  read from your machine, and no API key or password is stored by the plugin.
- One skill (`skills/granite-manager`) and `GEMINI.md`: short notes telling the
  agent how to use the server.
- No hooks, commands, scripts or binaries.

Privacy policy: https://granite-manager.com/privacy-policy

## License

MIT
