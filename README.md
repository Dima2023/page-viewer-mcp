# Web Page Viewer for AI Agents (MCP)

[![Web Page Viewer for AI Agents MCP connector](https://glama.ai/mcp/connectors/io.github.Dima2023/page-viewer-mcp/badges/score.svg)](https://glama.ai/mcp/connectors/io.github.Dima2023/page-viewer-mcp)

A remote MCP server that gives an AI agent eyes on the web: open any public web page in a real browser, read its text, take a screenshot the model can see, or save a PDF. One tool call per page.

- **Endpoint:** `https://jinn-apps--page-viewer-mcp.apify.actor/mcp` (Streamable HTTP)
- **Store page and docs:** https://apify.com/jinn-apps/page-viewer-mcp
- **Official MCP Registry name:** `io.github.Dima2023/page-viewer-mcp`
- **Publisher:** JINN Apps

This repository holds the public documentation and the registry manifest (`server.json`). The server itself is hosted on Apify, so there is nothing to install.

## Tools

| Tool | What the agent gets |
| --- | --- |
| `view_page` | A screenshot the model can look at (desktop or mobile, optional full page up to 5000 px), plus title, HTTP status and a text preview |
| `read_page` | Title, HTTP status and the readable text of the page (JavaScript is executed), no image |
| `save_page` | A link to a full-page PNG or an A4 PDF |

Cookie banners (OneTrust, Cookiebot, Didomi, Usercentrics and common patterns) are hidden automatically.

## Connect

You need an Apify account and its API token (Apify Console → Settings → API & Integrations). Never commit the token.

### Claude Code

```bash
claude mcp add --transport http web-page-viewer https://jinn-apps--page-viewer-mcp.apify.actor/mcp \
  --header "Authorization: Bearer YOUR_APIFY_API_TOKEN"
```

### Cursor (`~/.cursor/mcp.json`)

```json
{
  "mcpServers": {
    "web-page-viewer": {
      "url": "https://jinn-apps--page-viewer-mcp.apify.actor/mcp",
      "headers": { "Authorization": "Bearer YOUR_APIFY_API_TOKEN" }
    }
  }
}
```

### VS Code (`.vscode/mcp.json`)

```json
{
  "servers": {
    "web-page-viewer": {
      "type": "http",
      "url": "https://jinn-apps--page-viewer-mcp.apify.actor/mcp",
      "headers": { "Authorization": "Bearer ${input:apify-token}" }
    }
  },
  "inputs": [
    { "id": "apify-token", "type": "promptString", "description": "Apify API token", "password": true }
  ]
}
```

### Claude Desktop and other clients

Any client that supports remote MCP servers over Streamable HTTP with a custom `Authorization` header can use the endpoint above.

## Example prompts

- "Open https://example.com and tell me what the page says."
- "Take a mobile screenshot of our pricing page and check that the buttons are visible."
- "Save https://example.com/report as a PDF."

## Pricing

Pay per event: $0.01 per successfully opened page, billed to your Apify account. Pages that cannot be opened are not charged, and your spending limit is respected. The server runs in your own Apify account, so Apify also bills that run's platform usage.

## Limits

Only public http(s) pages. Pages behind a login, a CAPTCHA or bot protection may show that wall instead of the content.

## Support

Open an issue in this repository or use the Issues tab on the [Apify store page](https://apify.com/jinn-apps/page-viewer-mcp).

## License

The documentation in this repository is MIT licensed. The hosted service is used under Apify's terms.
