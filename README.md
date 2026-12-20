# SKAWR plugin for Claude

SKAWR is a growth system for online stores on Salla, Zid and Shopify: one connected system of products, not four tools that never talk.

- **SKAWR Search**: search that understands Arabic and English, fixes typos and puts the closest match in stock first.
- **Storefront guidance**: SkawrBar for offers and new collections, the search widget and short surveys.
- **SkawrBot**: answers shoppers' shipping, returns and product questions from the store's own FAQ and catalogue.
- **SKAWR Analytics**: funnels, retention and revenue by tool, so the merchant sees what drives sales.
- **CRO by our team**: project-based conversion work on the store, using the same data.

Each product feeds the others: every search that found nothing and every question SkawrBot missed lands in one list, with a fix. This plugin brings that system into Claude, so a merchant can ask about their store in Arabic or English and act on the answer.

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
- Support: https://skawr.com/support or support@skawr.com

## License

MIT, see `LICENSE`.
