# Stackwatch MCP server

[![Add to Kiro](https://kiro.dev/images/add-to-kiro.svg)](https://kiro.dev/launch/mcp/add?name=stackwatch&config=%7B%22url%22%3A%22https%3A//api.stackwatch.de/mcp%22%2C%22disabled%22%3Afalse%2C%22autoApprove%22%3A%5B%5D%7D)
[![Add to Cursor](https://cursor.com/deeplink/mcp-install-dark.svg)](https://cursor.com/en/install-mcp?name=stackwatch&config=eyJ1cmwiOiJodHRwczovL2FwaS5zdGFja3dhdGNoLmRlL21jcCJ9)
[![Install in VS Code](https://img.shields.io/badge/VS_Code-Install_Stackwatch-0098FF?logo=visualstudiocode&logoColor=white)](https://insiders.vscode.dev/redirect/mcp/install?name=stackwatch&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A//api.stackwatch.de/mcp%22%7D)

Stackwatch tells you when a CVE is **actually exploitable in your code**, instead of flooding you with every advisory for every dependency. This repository holds the client configuration for the hosted Stackwatch MCP server. The server itself is operated by Stackwatch; there is nothing to install or run.

- **Server URL:** `https://api.stackwatch.de/mcp` (Streamable HTTP)
- **Sign-in:** OAuth 2.1. You sign in to Stackwatch, choose the organizations the assistant may use, and grant full or read-only access. No API key to copy.
- **Docs:** https://stackwatch.de/en/help/mcp-server
- **Overview:** https://stackwatch.de/en/mcp

## What you can do

- "What's critical in Stackwatch today?" Alerts that really affect you come first, then those still under review with the open question, then the ones checked as likely not affected.
- "Show me this alert. Which projects are affected and which version fixes it?"
- "Acknowledge the OpenSSL alert so the team knows I'm on it."
- "Which of my clients are affected by this CVE?" (across several organizations)

83 tools cover alerts, projects, servers, components, TLS domains, open questions, reports and the audit log. 39 only read. Writing tools need full access and never manage accounts, members, keys or connections. Every change appears in Stackwatch's tamper-evident audit log with the connection that made it.

## Connect

| Client | How |
| --- | --- |
| Claude | Settings → Connectors → Add custom connector → `https://api.stackwatch.de/mcp` |
| ChatGPT | Settings → Apps → Developer mode → Create → `https://api.stackwatch.de/mcp`, auth OAuth |
| Cursor | "Add to Cursor" button above, or add `mcp.json` to your project |
| Gemini CLI / Antigravity | `gemini extensions install https://github.com/stackwatch-de/stackwatch-mcp` |
| VS Code | "Install in VS Code" button above, or command palette → "MCP: Add Server" → HTTP |
| Kiro | "Add to Kiro" button above |
| Anything else | Any MCP client with Streamable HTTP and OAuth: `https://api.stackwatch.de/mcp` |

You need a Stackwatch account. Start the 14-day trial at https://stackwatch.de. The MCP server is included in every plan.

## Compliance

- Operated by Riddle Technologies AG, ISO 27001 certified (TÜV)
- GDPR compliant, data processing agreement available
- Hosted in Frankfurt, backups in Luxembourg, no personal data in the US

Privacy: https://stackwatch.de/en/privacy · Terms: https://stackwatch.de/en/terms · Support: hallo@stackwatch.de

## License

The configuration files in this repository are MIT licensed. The Stackwatch service is subject to its own terms.
