# AceRDP.io MCP server

<img src="logo.png" width="96" alt="AceRDP.io">

Buy and run Windows RDP and Linux VPS servers from any AI assistant. AceRDP.io hosts the server; there is nothing to install.

- **Endpoint:** `https://acerdp.io/mcp` (Streamable HTTP)
- **Sign-in:** OAuth 2.1 with AceRDP.io's own authorization server (dynamic client registration, PKCE). You approve the app in your AceRDP.io account and choose read-only or full access.
- **Official MCP Registry:** `io.acerdp/acerdp`
- **Docs:** https://acerdp.io/api-docs and https://acerdp.io/knowledgebase/managing-your-servers-from-claude-chatgpt-or-cursor

## What it can do

66 tools, one per operation of the AceRDP.io API:

- list plans, locations and systems, quote and buy a server (from 15€ a month, Netherlands, UK or US)
- start, restart and shut down, reinstall, renew and upgrade
- add memory, storage or IP addresses
- lock Remote Desktop or SSH to your own address, brute-force protection, SSH keys
- run the Repair Wizard, which finds why a server cannot be reached and fixes it
- invoices, transactions, tickets, notifications, webhooks and an events feed

Paid actions spend from the account's prepaid balance, are confirmed by you and stay under a daily limit. A read-only connection is offered only the read tools.

## Connect

Most clients take the URL alone:

```json
{
  "mcpServers": {
    "acerdp": { "url": "https://acerdp.io/mcp" }
  }
}
```

Claude: Settings > Connectors > Add custom connector, URL `https://acerdp.io/mcp`.

## Support

support@acerdp.io

This repository only describes the hosted server; the server itself runs at acerdp.io.
