# Vivalbo MCP server

Remote MCP server (Streamable HTTP, no auth, read-only) with live Vivalbo pricing and product info.

**URL:** `https://vivalbo.com/wp-json/vivalbo/v1/mcp`

## Tools

| Tool | What it does |
|---|---|
| `get_pricing` | PRO and PRO+ plans (monthly, yearly), photo packs without subscription, free trial, launch bonus. USD, EUR, PLN or UAH. |
| `calculate_cost` | The cheapest ways to get N living photos (plans, packs, or a mix), with price per photo. Example: 3 graduation albums x 25 photos = 75. |
| `get_features` | How Vivalbo works, who it is for, features, privacy, languages. |
| `get_signup_info` | Free trial sign-up, pricing and help pages in any of the 8 site languages, contact e-mail. |

Prices come from the same settings as the Pricing page, so they are always current. The server never creates accounts or makes purchases.

## Connect

**Claude Code**

```
claude mcp add --transport http vivalbo https://vivalbo.com/wp-json/vivalbo/v1/mcp
```

**Claude Desktop / claude.ai:** Settings → Connectors → Add custom connector → paste the URL.

**Cursor, VS Code and other clients** (`mcp.json`):

```json
{
  "mcpServers": {
    "vivalbo": { "type": "http", "url": "https://vivalbo.com/wp-json/vivalbo/v1/mcp" }
  }
}
```

## Example

> "I shoot 4 graduation classes a year, about 20 living photos per class. What's the cheapest way to pay for it?"

The agent calls `calculate_cost` with `{"photos": 80, "currency": "usd"}` and gets the options from cheapest, the photos left over (they carry over) and the free trial details.
