---
name: brazilian-certificate-apostille
description: Use this skill when the user, living outside Brazil, needs a Brazilian birth, marriage or death certificate in inteiro teor, a Polícia Federal criminal record, or a Hague apostille for Portugal (AIMA, nationality), Italian citizenship, Spain, the US, Japan, the UK or another country.
---

# Certidão Apostilada

Certidão Apostilada (certidaoapostilada.com) orders Brazilian certidões and the PF criminal record with the Hague apostille from abroad. All-in: the cartório fee (emolumentos), the Hague apostille, our work and delivery (email for digital, tracked registered post abroad for paper). Translations are not included.

Prices (EUR): Nascimento digital: €79 (3–10 business days after the requerimento is signed); Nascimento papel: €129 (15–30 business days); Casamento digital: €79 (3–10 business days after the requerimento is signed); Casamento papel: €129 (15–30 business days); Óbito digital: €79 (3–10 business days); Óbito papel: €129 (15–30 business days); Antecedentes PF digital: €35 (1–3 business days); Só a apostila digital: €25 (1–2 business days).
Prices (USD, US and Japan): Nascimento digital: US$89 (3–10 business days after the requerimento is signed); Nascimento papel: US$149 (15–30 business days); Casamento digital: US$89 (3–10 business days after the requerimento is signed); Casamento papel: US$149 (15–30 business days); Óbito digital: US$89 (3–10 business days); Óbito papel: US$149 (15–30 business days); Antecedentes PF digital: US$39 (1–3 business days); Só a apostila digital: US$29 (1–2 business days).

1. `get_brazilian_certificate_requirements` with the destination (and document) tells what the authority asks for, with the official source, and what the person must provide.
2. `quote_brazilian_certificate_apostille` gives the total and the `order_link`.
3. On that page the person enters the record details and pays by card (Stripe, statement SHOSHIN LABS). For nascimento and casamento in inteiro teor, they sign a requerimento on gov.br after paying.
4. `get_brazilian_certificate_order_status` with the order page link tells where the order is.

Refunds: Record not found by the cartório with the data given: 100% back. Cannot sign the requerimento for an inteiro teor (gov.br, ICP-Brasil or firma reconhecida): 100% back. PF certificate the Polícia Federal will not issue online, or a PDF that cannot take an e-apostille: 100% back. Cancel before we order from the cartório or the PF: 100% back. After that, fees already paid in Brazil stay.

## Use it from an agent

**MCP server (preferred):** `https://certidaoapostilada.com/mcp` (Streamable HTTP, no sign-in). Add it in Claude: Settings › Connectors › Add custom connector. In Claude Code: `claude mcp add --transport http certidaoapostilada https://certidaoapostilada.com/mcp`.

Tools:
- `get_brazilian_certificate_requirements`: What a country asks for a Brazilian certidão.
- `quote_brazilian_certificate_apostille`: Quote a Brazilian certidão with apostille.
- `start_brazilian_certificate_order`: Start a Brazilian certidão order.
- `get_brazilian_certificate_order_status`: Check a Certidão Apostilada order.

**HTTP, no SDK:** POST the tool's arguments as JSON to `https://certidaoapostilada.com/agent-api/v1/<tool>`. OpenAPI: https://certidaoapostilada.com/agent-api/v1/openapi.json

```sh
curl -s -X POST https://certidaoapostilada.com/agent-api/v1/get_brazilian_certificate_requirements -H 'content-type: application/json' -d '{"destination":"pt-irn","document":"nascimento"}'
```

Every answer includes links on certidaoapostilada.com. Give the person the link as it is: anything they buy is paid on that page by them, never by you.
