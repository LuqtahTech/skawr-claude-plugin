# SKAWR plugin for Claude

SKAWR is smart search, recommendations and SkawrBot for stores on Salla, Shopify and Zid. This plugin connects Claude to your SKAWR account so you can ask about your own store in English or Arabic: how search is performing, which searches find nothing, how healthy the catalogue is, what shoppers ask SkawrBot, and how close you are to your plan's limits.

It bundles the SKAWR connector and five skills:

- **store-report**: a short weekly report on search, catalogue, sales from search and plan usage, with the few actions worth taking.
- **fix-failed-searches**: finds searches that returned nothing or were abandoned, checks the catalogue for what the shopper meant, and proposes synonyms, redirects or pinned products.
- **tune-skawrbot**: reads recent SkawrBot conversations, finds questions it could not answer, and proposes FAQ answers, a greeting or suggested questions.
- **fix-catalogue**: checks for products missing from search or showing badly, explains why, and proposes a resync when the last sync did not finish.
- **plan-a-promotion**: plans a sale or season and sets it up with a scheduled SkawrBar, products shown first for the searches that matter, and recommendation rows.

## Install

Add SKAWR from the Claude directory on claude.ai. In Claude Code you can also run:

```
/plugin install skawr --marketplace LuqtahTech/skawr-claude-plugin
```

## Requirements

A SKAWR account with at least one store. Start a free trial at https://skawr.com/search. The first time Claude uses a SKAWR tool, it asks you to sign in with your SKAWR account.

## What the plugin connects to and sends

The plugin declares one remote MCP server, `https://mcp.skawr.com/mcp`, run by SKAWR. Sign-in uses OAuth with your SKAWR account; the plugin stores no password or key. Claude sends that server the tool calls it makes, such as the store and date range for a report, or a search rule you asked for. The server returns data for stores your account can see. The plugin itself runs no local code, has no hooks, and sends nothing anywhere else.

## Changes always wait for your approval

The connector can propose a small set of storefront changes: search rules, SkawrBars (scheduled or not), SkawrBot answers, sold-out and recommendation settings, notifications and a catalogue resync. No change applies from Claude. Each one returns a preview and a link, and it applies only after an owner or admin approves it in the SKAWR dashboard. An applied change can be undone within 24 hours. Plan, team and API key changes are owner-only and also need a fresh sign-in. The connector never shows an API key or handles payment details.

## Privacy and support

- Privacy policy: https://skawr.com/privacy
- Terms: https://skawr.com/terms
- Documentation: https://skawr.com/search/ai-assistants
- Support: support@skawr.com or https://skawr.com/contact

## License

MIT, see `LICENSE`.
