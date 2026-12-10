# LopeBase plugin for Claude

[LopeBase](https://lopebase.com) watches the sites and apps you run and tells you what needs attention. This plugin connects Claude to your LopeBase workspace so you can ask about your properties in plain language and do the work from Claude.

## What you can do

- Check health across every property: failing uptime and error checks, connections that stopped refreshing, and steps waiting on you.
- Read search data from Google Search Console and Bing Webmaster Tools.
- Read traffic from Google Analytics, PostHog, Plausible, Cloudflare Web Analytics, or LopeBase's own cookieless pageview counter.
- See revenue and signups from Stripe, Polar, or your app's own LopeBase adapter.
- Plan and write articles, track keywords, and run SEO audits.

## What's inside

- The LopeBase MCP server at `https://app.lopebase.com/api/mcp/claude`. You sign in with your LopeBase account the first time a tool runs, and choose what Claude can do.
- Two skills: `site-check-in` (a weekly look at what needs attention) and `search-opportunities` (Search Console queries worth fixing).

## Requirements

A LopeBase workspace with at least one property. Sign up at [lopebase.com](https://lopebase.com).

## Install

In Claude Code:

```
/plugin install lopebase --marketplace Jackalope-Dev/lopebase-claude-plugin
```

In Claude Desktop or claude.ai, you can also add the server on its own: Settings > Connectors > Add custom connector, with the URL above.

## Help

- Docs: https://lopebase.com/docs/mcp-server
- Support: https://lopebase.com/contact
- Privacy: https://app.lopebase.com/legal/privacy

## License

MIT
