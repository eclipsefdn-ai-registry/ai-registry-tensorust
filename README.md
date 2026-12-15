# AI Registry — Tensorust

Organization repository for the [AI Registry](https://github.com/eclipsefdn-ai-registry/ai-registry-core), maintained by [Tensorust](https://tensorust.com). Contains approvals for AI artifacts published or approved by Tensorust.

## Documentation

See the [Organization Guide](https://github.com/eclipsefdn-ai-registry/ai-registry-core#organization-guide) in the central repository for how organization repos work, how to add approvals, and how validation runs.

## Tensorust MCP servers

Hosted, remote MCP servers (Streamable HTTP). Free answers work without a key; paid features sign in through OAuth.

| Server | What it does | Endpoint |
|---|---|---|
| `com.tensorust/sanctions-screening` | Screen names against US, UK, EU and UN restricted-party and sanctions lists | `https://feed.tensorust.com/mcp` |
| `com.tensorust/company-ownership-data` | US company ownership and control records from public filings | `https://shop.tensorust.com/api/mcp` |
| `com.tensorust/llm-api-prices` | Current LLM API prices across providers and hosts | `https://prices.tensorust.com/mcp` |
| `com.tensorust/llm-cost-audit` | Audit LLM API spend and find cheaper equivalents | `https://spend.tensorust.com/mcp` |
| `com.tensorust/llm-router` | Pick the cheapest model that holds quality for a request | `https://router.tensorust.com/api/mcp` |
| `com.tensorust/llm-budget` | Hard LLM budget caps for agents | `https://budget.tensorust.com/api/budget/mcp` |
| `com.tensorust/coding-agent-memory` | Persistent memory of what worked in a codebase, for coding agents | `https://scout.tensorust.com/api/scout/mcp` |
| `com.tensorust/drone-airspace-tfr` | FAA temporary flight restrictions and drone airspace checks | `https://uas.tensorust.com/api/mcp` |
| `com.tensorust/sbom-vulnerability-audit` | SBOM generation and vulnerability audit with signed attestations | `https://sbom.tensorust.com/mcp` |

## Tensorust Agent Skills and Plugins

- **Agent Skills** ([Mattbusel/tensorust-skills](https://github.com/Mattbusel/tensorust-skills)): sanctions screening, counterparty screening, drone airspace check, LLM API cost, LLM cost optimization, SBOM audit, IDR offer, BDC mark cross-check.
- **Agent Plugins**, one per hosted server: [llm-api-prices](https://github.com/tensorust-ai/llm-api-prices-mcp), [sanctions-screening](https://github.com/tensorust-ai/sanctions-screening-mcp), [drone-airspace-tfr](https://github.com/tensorust-ai/drone-airspace-tfr-mcp), [llm-router](https://github.com/tensorust-ai/llm-router-mcp), [llm-cost-audit](https://github.com/tensorust-ai/llm-cost-audit-mcp), [company-ownership-data](https://github.com/tensorust-ai/company-ownership-data-mcp), [sbom-vulnerability-audit](https://github.com/tensorust-ai/sbom-vulnerability-audit-mcp).

## Tools Tensorust approves

Official MCP servers from the vendors of services Tensorust builds on:

| Server | Vendor |
|---|---|
| `io.github.github/github-mcp-server` | GitHub |
| `com.stripe/mcp` | Stripe |
| `com.apify/apify-mcp-server` | Apify |
| `co.huggingface/hf-mcp-server` | Hugging Face |
| `com.notion/mcp` | Notion |
| `com.zapier/mcp` | Zapier |
| `io.github.ChromeDevTools/chrome-devtools-mcp` | Chrome DevTools (Google) |
| `com.postman/postman-mcp-server` | Postman |
| `com.resend/mcp` | Resend |
