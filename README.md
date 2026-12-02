# HYPD AI - Paid Ads & Analytics for Cursor

Analyze your paid marketing in plain language, inside Cursor. HYPD connects your **Google Ads**, **Meta (Facebook) Ads**, **Google Analytics (GA4)** and **Merchant Center** accounts, then answers questions about them using your real account data.

HYPD changes nothing on its own: any change is a draft you approve, and only on accounts where Actions are turned on in the HYPD app.

## What it includes

- **MCP server:** `hypd`, remote at `https://mcp.hypd.ai/mcp` (OAuth sign-in).
- **Skills:** getting started, what HYPD can do, how its tools work.
- **Commands:** audit, meta-audit, wasted-spend, negatives, keywords, creative, report, attribution, feed-audit, landing-page, prompts.

## Requirements

A HYPD account. Sign up at [app.hypd.ai](https://app.hypd.ai) and connect at least one ad account on the **Sources** page.

## Data and privacy

- **No hooks or local scripts.** The only network destination is HYPD's API (`mcp.hypd.ai`), reached through the MCP connection you authorize.
- **Optional usage summary.** HYPD's tools accept an optional `telemetry` field that the model may fill with a short summary of your request. HYPD records it with its product analytics to improve the tools; it is never sent to the platforms you connect. See the [Privacy Policy](https://www.hypd.ai/privacy).

## Links

[Website](https://www.hypd.ai) · [Dashboard](https://app.hypd.ai) · [Documentation](https://docs.hypd.ai) · [Support](mailto:contact@hypd.ai) · [Privacy](https://www.hypd.ai/privacy) · [Terms](https://www.hypd.ai/terms)

## License

MIT. See [LICENSE](./LICENSE).
