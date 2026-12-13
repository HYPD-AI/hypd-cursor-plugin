# HYPD AI - Paid Ads & Analytics for Cursor

Analyze and manage your paid marketing in plain language, inside Cursor. HYPD connects your **Google Ads**, **Meta (Facebook) Ads**, **Google Analytics (GA4)** and **Merchant Center** accounts, then answers questions about them using your real account data.

HYPD changes nothing on its own: any change is a draft you approve, and only on accounts where Actions are turned on in the HYPD app.

## Install

Cursor is now part of Grok Build. To get the full plugin (skills, commands and the MCP server), install it from a terminal:

```
grok plugin install HYPD-AI/hypd-grok-plugin --trust
```

To add only the MCP server, put this in `.cursor/mcp.json` in your project, or in `~/.cursor/mcp.json` for all projects:

```json
{
  "mcpServers": {
    "hypd": {
      "url": "https://mcp.hypd.ai/mcp/latest"
    }
  }
}
```

The first time you use HYPD, the editor asks you to sign in to the **hypd** MCP server: approve it in the browser with your HYPD login. Then try "List my Google Ads accounts."

## What you can do

- **Google Ads:** campaign performance, spend, ROAS and CPA, account overviews, custom queries across any date range
- **Meta (Facebook) Ads:** campaign, ad set and ad performance, creative details, audience insights, catalogs, lead forms
- **Meta Ad Library:** search competitors' live and past ads across Facebook and Instagram
- **Google Analytics (GA4):** ecommerce and campaign performance, landing pages, funnels, conversion paths, attribution comparison
- **Merchant Center:** feed diagnostics, disapproved products, product performance, price competitiveness, competitive visibility
- **Research:** keyword ideas and search volume, competitor ads via Google Ads Transparency, live SERP and Shopping data
- **Landing pages:** instant quality audits, performance scores, resource breakdowns, screenshots
- **Prompt templates, marketing skills and saved business context**, so every answer reflects your accounts, brand and goals

Try:

```
Audit my account and tell me where budget is being wasted.
How are my Meta ads performing, and which creatives are fatiguing?
Compare attribution between Google Analytics and Google Ads.
Show the ads a competitor is running on Facebook and Instagram.
```

## What's included

- **MCP server:** `hypd`, remote at `https://mcp.hypd.ai/mcp/latest` (streamable HTTP, OAuth sign-in)
- **Skills:** getting started, what HYPD can do, how its tools work
- **Commands:** `/audit`, `/meta-audit`, `/wasted-spend`, `/negatives`, `/keywords`, `/creative`, `/report`, `/attribution`, `/feed-audit`, `/landing-page`, `/prompts`

## Requirements

A HYPD account. Sign up at [app.hypd.ai](https://app.hypd.ai) and connect at least one ad account on the **Sources** page.

## Safety, data and privacy

- **Changes are drafts.** HYPD proposes changes as Change Drafts that you approve, and only on accounts where an owner turned on Actions in the HYPD app.
- **One destination.** The only network destination is HYPD's own API (`mcp.hypd.ai`), reached through the MCP connection you authorize.
- **No local code.** No hooks, scripts or executables. Sign-in is OAuth, so no API keys; ad-platform credentials stay with HYPD, not in your editor.

## Links

**Product:** [Dashboard](https://app.hypd.ai) · [Google Ads MCP](https://www.hypd.ai/google-ads-mcp) · [Meta Ads MCP](https://www.hypd.ai/meta-ads-mcp) · [Documentation](https://docs.hypd.ai) · [Support](mailto:contact@hypd.ai)

**Company:** [Website](https://www.hypd.ai) · [Privacy Policy](https://www.hypd.ai/privacy) · [Terms](https://www.hypd.ai/terms)

## License

MIT. See [LICENSE](./LICENSE).
