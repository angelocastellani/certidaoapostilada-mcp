# Certidão Apostilada MCP server

Brazilian certidões and PF record with Hague apostille, from abroad: rules, price, order link.

Remote MCP server, Streamable HTTP, **no sign-in**: `https://certidaoapostilada.com/mcp`. Official MCP Registry name: `com.certidaoapostilada/certidaoapostilada`. Docs: https://certidaoapostilada.com/agents

## Tools

- `get_brazilian_certificate_requirements`: Use this when a Brazilian abroad asks which certidão, which version (digital or paper original) or whether an apostille or translation is needed for a destination: Portugal residence (AIMA) or nationality, Italian citizenship, Spain, the US, Japan, the UK and Ireland, or another Hague country. Returns the destination's rules from official sources (version asked, validity, translation, a note, the source link, checked 2026-12-02), the version the site recommends and why, and what the person must provide for each document. Do not use for a price: use quote_brazilian_certificate_apostille. Free.
- `quote_brazilian_certificate_apostille`: Use this when someone asks what a Brazilian certidão (birth, marriage, death, inteiro teor), the Polícia Federal criminal record or a Hague apostille costs ordered from abroad, or how long it takes. Returns price lines and the all-in total in EUR or USD (digital €79, paper original €129, PF €35, apostille only €25), typical business-day times, what is included, refunds and the order link. Do not use for translations. Free.
- `start_brazilian_certificate_order`: Use this when the person is ready to order a Brazilian certidão, PF criminal record or apostille. Returns the order link with the document, destination, version and currency filled in, the price and the typical time. On that page the person enters the record details (name, date, cartório city) and pays by card; nothing is created or charged by this call. Do not use only to compare prices: use quote_brazilian_certificate_apostille. Free; the order is from €25.
- `get_brazilian_certificate_order_status`: Use this when someone who already ordered asks where their Certidão Apostilada order is. Pass the order page link from the confirmation email (certidaoapostilada.com/pedido/…) or the id in it. Returns the status (not paid, paid, requested from the cartório, issued, apostilled, sent, delivered, not found, refunded), whether a requerimento still needs signing, and the order page link; no names, emails or record data. Do not use for new quotes. Free.

## Connect

- **Claude** (web, desktop, mobile): Settings › Connectors › Add custom connector › `https://certidaoapostilada.com/mcp?src=site`
- **Claude Code**: `claude mcp add --transport http certidaoapostilada https://certidaoapostilada.com/mcp`, or as a plugin: `/plugin marketplace add angelocastellani/certidaoapostilada-mcp` then `/plugin install certidaoapostilada@certidaoapostilada-mcp`
- **Gemini CLI**: `gemini extensions install https://github.com/angelocastellani/certidaoapostilada-mcp`
- **Cursor**: [Add to Cursor](https://cursor.com/en/install-mcp?name=certidaoapostilada&config=eyJ1cmwiOiJodHRwczovL2NlcnRpZGFvYXBvc3RpbGFkYS5jb20vbWNwP3NyYz1jdXJzb3IifQ==)
- **VS Code**: [Install in VS Code](https://insiders.vscode.dev/redirect?url=vscode%3Amcp%2Finstall%3F%257B%2522name%2522%253A%2522certidaoapostilada%2522%252C%2522type%2522%253A%2522http%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fcertidaoapostilada.com%252Fmcp%253Fsrc%253Dvscode%2522%257D)
- **ChatGPT**: Settings › Apps › Advanced settings › Developer mode › Create app › `https://certidaoapostilada.com/mcp?src=chatgpt`
- **Any agent with skills**: `npx skills add angelocastellani/certidaoapostilada-mcp` (skill `brazilian-certificate-apostille`)
- **No MCP?** POST JSON to `https://certidaoapostilada.com/agent-api/v1/<tool>` ([OpenAPI](https://certidaoapostilada.com/agent-api/v1/openapi.json)).

## Privacy and support

The server logs each call (time, tool, the client app's name, a daily hash of the network address) to count use; it does not keep what you ask. Privacy: https://certidaoapostilada.com/privacy · Support: hello@certidaoapostilada.com · Run by Shoshin Labs.

This repo holds only the manifests and docs that let agents install the hosted server; the service itself runs at https://certidaoapostilada.com.
