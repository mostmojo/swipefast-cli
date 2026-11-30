# Installing the Swipefast MCP server in Cline

Swipefast is a hosted MCP server: there is nothing to clone, build or run.
Cline connects to it over Streamable HTTP with the user's connection key.

1. Ask the user for their Swipefast connection key. They find it in Swipefast
   under **Settings → AI connection → Your connection key** (it starts with
   `sf_live_`). Don't guess it and don't print it back in full.
2. Add this to `cline_mcp_settings.json` (Cline: MCP Servers → Configure →
   Configure MCP Servers), replacing the placeholder with their key:

```json
{
  "mcpServers": {
    "swipefast": {
      "type": "streamableHttp",
      "url": "https://swipefast.io/api/mcp",
      "headers": {
        "Authorization": "Bearer sf_live_your_key_here"
      }
    }
  }
}
```

   Keep `"type": "streamableHttp"`. Without it Cline tries the older SSE
   transport, which Swipefast doesn't offer.
3. Check the connection by calling the `account_summary` tool. It only reads.

## Rules for the agent

- New checkouts are drafts. Publishing is the user's decision: `publish_checkout`
  only asks, and they confirm it in Swipefast.
- On a live checkout, anything that touches money (prices, delivery links,
  payment plans, new offers) becomes an approval request, not a change.
- Never invent prices or delivery links: ask the user.

Optional: copy `skills/swipefast` into Cline's skills folder for the full
rules. Docs: https://swipefast.io/cline and https://swipefast.io/developers/mcp
