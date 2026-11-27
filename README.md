# Deviantly Plugin for Grok Build

Official [Deviantly](https://deviantly.ai) plugin for **Grok Build**, bundling the hosted **Deviantly MCP Server** (`https://mcp.deviantly.ai/mcp`) and four domain-specific agent skills for social commerce, Print-on-Demand (POD), and TikTok Shop Dropshipping research.

## What's Included

- **Hosted MCP Server (`.mcp.json`)**: Connects to `https://mcp.deviantly.ai/mcp` over Streamable HTTP with OAuth 2.1 (PKCE + CIMD/DCR). Sign in with your Deviantly account on first authenticated tool call; no manual API keys or local secrets required.
- **Skills (`skills/`)**:
  - `deviantly-code-mode`: Cloudflare-style Code Mode playbook (`search` + `execute` + `docs` + `whoami`) for chaining multi-step trend queries in a single round-trip.
  - `deviantly-metrics`: Authoritative metric formulas and interpretation thresholds (`saturation_pct`, `buy_intent_pct`, `opportunity_score`, `early_score`, `demand_ratio`, lifecycle `state`).
  - `pod-winner-research`: 4-step Print-on-Demand winner discovery workflow (t-shirts, hoodies, mugs, tumblers, wall art, ornaments, stickers).
  - `dropship-trend-radar`: End-to-end TikTok Shop dropshipping breakout detection, category saturation audit, viral video hook research, and creator vetting.

## Install in Grok Build

Inside Grok Build, open `/marketplace` and install `deviantly`, or run from the terminal:

```bash
grok plugin install deviantly --trust
```

## Security & Privacy

- **Zero local code execution**: This plugin contains no hooks, shell scripts, binaries, or `postinstall` steps.
- **Network endpoints**: Connects solely to `https://mcp.deviantly.ai/mcp` (and standard OAuth 2.1 discovery/authorization endpoints under `https://mcp.deviantly.ai`).
- **Authentication**: Uses OAuth 2.1 browser sign-in with PKCE; never reads `~/.ssh`, `.env`, or local credentials.
- **Documentation**: https://mcp.deviantly.ai/docs
- **Privacy Policy**: https://deviantly.ai/privacy
- **Terms of Service**: https://deviantly.ai/terms

## License

MIT License — see [LICENSE](LICENSE).
