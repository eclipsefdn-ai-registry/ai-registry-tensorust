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

## Developer plugins and standalone skills

[Choose a workflow for Claude Code or Codex](https://github.com/Mattbusel/tensorust-skills#developer-tools-for-claude-code-and-codex). Install the standalone skill if your client does not support plugins. Both forms refer to the same pinned source.

| Plugin | Task |
|---|---|
| [throng-review](https://github.com/Mattbusel/tensorust-skills/tree/97142cbeb6a7e68175e6c311a5aa931938d27ac6/plugins/throng-review) | Check a saved pull request review against Git or run Claude Code and Codex with tests |
| [prompt-confidence](https://github.com/Mattbusel/tensorust-skills/tree/97142cbeb6a7e68175e6c311a5aa931938d27ac6/plugins/prompt-confidence) | Compare token confidence across two OpenAI evaluations |
| [customer-llm-cost](https://github.com/Mattbusel/tensorust-skills/tree/97142cbeb6a7e68175e6c311a5aa931938d27ac6/plugins/customer-llm-cost) | Allocate model usage to customers with a contract discount |
| [klv-regression](https://github.com/Mattbusel/tensorust-skills/tree/97142cbeb6a7e68175e6c311a5aa931938d27ac6/plugins/klv-regression) | Compare MISB ST 0601 metadata before and after an encoder change |
| [lorenz-vj-loop](https://github.com/Mattbusel/tensorust-skills/tree/97142cbeb6a7e68175e6c311a5aa931938d27ac6/plugins/lorenz-vj-loop) | Render a loopable Lorenz camera orbit for a live show |
| [receiver-replay](https://github.com/Mattbusel/tensorust-skills/tree/97142cbeb6a7e68175e6c311a5aa931938d27ac6/plugins/receiver-replay) | Check missed and false Remote ID alerts against labeled captures |
| [retry-spend](https://github.com/Mattbusel/tensorust-skills/tree/97142cbeb6a7e68175e6c311a5aa931938d27ac6/plugins/retry-spend) | Replay provider errors under a shared retry budget |

The saved review check uses Git and Node.js locally. A fresh AI review shares a committed diff with the selected providers and may incur model charges. The other six workflows require their respective command-line tools and include a GitHub Actions example.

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
