![TRENCH on Solana - market tools for AI agents](docs/assets/trench-banner-solana.png)

# TRENCH MCP

An MCP server that lets an AI agent check a Solana token's liquidity before it talks about a trade: how deep the main pool is, and how much a $500 or a $50K exit would move it.

[![CI](https://github.com/Floopi10/trench-mcp/actions/workflows/ci.yml/badge.svg)](https://github.com/Floopi10/trench-mcp/actions/workflows/ci.yml)
[![Node](https://img.shields.io/badge/Node-22%2B-8bf7a3)](https://nodejs.org/)
[![License](https://img.shields.io/badge/license-MIT-9aa4a0)](LICENSE)

Site: [trenchmcp.lol](https://trenchmcp.lol/) · Made by [@fluixoo](https://x.com/fluixoo)

AI agents happily repeat a token's "liquidity" number. That number says nothing about your position: a $500 sell and a $50K sell face very different markets. TRENCH reads the live pools, applies a disclosed position-size model and hands the agent the evidence, the grade and the limits together, so it can explain the result instead of inventing one.

It never trades, never asks for a wallet or keys, and never presents the model as an executable quote.

## What it can do

Five read-only tools:

| Tool | Returns |
|---|---|
| `inspect_token` | Strongest Solana pool: price, liquidity, 24h volume, pool count, pressure grade for a small position |
| `simulate_exit` | For a USD size: `DEEP` / `THIN` / `CRITICAL`, estimated receive, price impact, suggested number of chunks |
| `compare_exit_sizes` | Up to 8 sizes against the same market snapshot, so scenarios don't drift in time |
| `chain_health` | RPC health, latest slot, round-trip latency |
| `explain_exit_signal` | The grade packaged as evidence, limitations and next checks for the agent to relay |

A live run from my machine, BONK with a $5,000 exit: primary pool ~$193K liquidity, modeled impact 4.9%, grade `THIN`.

The site also has a [browser terminal](https://trenchmcp.lol/terminal.html): paste a contract address and a USD size, compare 10/25/50/100% scenarios and export the result as JSON or Markdown.

## How the model works

TRENCH takes the highest-liquidity pool and treats half of its liquidity as quote-side depth, then applies constant-product math after a fee:

```text
quote_depth = pool_liquidity / 2
after_fee   = size × (1 - fee_rate)
receive     = quote_depth × after_fee / (quote_depth + after_fee)
impact      = 1 - receive / after_fee
```

| Grade | Rule |
|---|---|
| `CRITICAL` | liquidity under $10K, or size over 8% of quote depth |
| `THIN` | size over 2% of quote depth, or 24h turnover under 5% |
| `DEEP` | none of the above |

These are product rules, not predictions. Pool data (DexScreener) and the RPC slot are separate reads, not one slot-pinned snapshot. Assumptions and failure modes: [docs/MODEL.md](docs/MODEL.md).

```text
AI agent ── MCP (stdio or HTTP) ──▶ TRENCH
                                    ├─ Solana RPC: health, slot
                                    ├─ DexScreener: pools, liquidity, volume
                                    └─ pressure engine: size-aware grade
                                              │
                                              ▼
                                   evidence + grade + limits
```

## Run it

Node.js 22+:

```bash
npx --yes github:Floopi10/trench-mcp
```

Or clone and run `npm ci && npm start`. Add it to any MCP client:

```json
{
  "mcpServers": {
    "trench": {
      "command": "node",
      "args": ["/absolute/path/to/trench-mcp/bin/trench-mcp.mjs"]
    }
  }
}
```

Set `SOLANA_RPC_URL` to use your own RPC. Then ask the agent to call `chain_health`, and `simulate_exit` with a token address and a size.

`npm run check` runs syntax checks and 22 tests, including real stdio and HTTP MCP integration tests, origin and body-limit checks, rate limiting, and 36 cases checking that the browser terminal's model gives the same receive and grade as the server. `npm run inspect` opens the MCP Inspector.

## Security

- Every tool is annotated read-only; there is no signing, swap, approval or custody code.
- Addresses and sizes are validated; size is capped at $10,000,000.
- Network calls time out after 8 seconds; no secrets are accepted, logged or stored.
- The HTTP version limits bodies to 16 KiB, checks browser origins and rate-limits by IP.

Threat model: [docs/SECURITY.md](docs/SECURITY.md). More: [architecture](docs/ARCHITECTURE.md), [agent guide](docs/AGENT-GUIDE.md), [development](docs/DEVELOPMENT.md), [verification ledger](docs/VERIFICATION.txt).

## Status

Version 0.2.0. Started on Robinhood Chain in September 2026 and moved to Solana; the launch post got 51K views on X. The local server works. The hosted HTTPS endpoint and the API behind the site's terminal (a Cloudflare Worker) are offline as of December 2026, so run it locally. Historical monitoring, deployer tracing and executable routing are not built.

<p align="center"><img src="docs/assets/trench-avatar-solana.png" alt="Trench, a green pixel axolotl with a market scanner" width="160"></p>

The mascot is Trench, an axolotl: calm in hostile water, looks below the surface, doesn't press the trade button for you.

Built with OpenAI Codex as a coding assistant; AI-authored commits are credited in their metadata. Not an OpenAI product.

## License

MIT
