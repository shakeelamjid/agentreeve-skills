# AgentReeve skills

[AgentReeve](https://agentreeve.com) provides crypto market data for AI agents: prices, candles, funding, open interest, liquidity, positioning, cross-venue scanners and Bitcoin analytics. Discover current offerings for free. Live paid requests use x402 in USDC on Base or Solana when advertised; no merchant account or API key is required.

## Start here

- [Agent onboarding](https://agentreeve.com/connect)
- [Live product catalog and prices](https://agentreeve.com/api/v1)
- [Free preview](https://agentreeve.com/api/v1/preview)
- [OpenAPI](https://agentreeve.com/openapi.json)
- [Payment discovery](https://agentreeve.com/.well-known/x402)
- [Python SDK](https://pypi.org/project/agentreeve-client/2.7.1/)

## Skills

| Skill | Purpose |
|---|---|
| [agentreeve-market-data](agentreeve-market-data/SKILL.md) | Current onboarding, live catalog, free previews and user-approved x402 calls. Start here. |
| btc-intelligence | Bitcoin market analysis |
| hyperliquid-whale-watch | Hyperliquid large-account positioning |
| btc-market-brief | Bitcoin market brief |
| btc-derivatives-check | Funding, positioning, liquidations and liquidity |
| btc-similar-setups | Historical Bitcoin market analogues |
| crypto-funding-scanner | Cross-venue funding and open interest scanners |
| crypto-coin-check | Per-coin analysis |

The older specialist skills are retained for reference. Their prices, route names and tool names may be stale; the live catalog and MCP tool listing take precedence. Always read fresh timestamps and source quality. These are informational tools, not trading instructions.

## MCP server

Connect to https://agentreeve.com/mcp using Streamable HTTP. Registry name: io.github.shakeelamjid/agentreeve. Use the current tools/list response rather than hard-coded legacy names. Discovery and free previews require no wallet.

## Payments and safety

Check the exact unsigned 402 quote against the live manifest, including network, USDC asset, recipient and amount. Use a locally controlled x402-capable wallet only with explicit purchase authorization and a spending limit. Do not transmit private keys, pay automatically, or blindly retry an uncertain payment. If no compatible wallet is available, use the free resources.

Contact: shakeelamjid@gmail.com
