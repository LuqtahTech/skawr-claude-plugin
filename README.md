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

Add SKAWR from the Claude directory: https://claude.ai/customize/plugins/id/1034dcfb-2063-4bdf-9e18-0dc739a03810%40anthropic-plugin-directory. In Claude Code you can also run:

```
/plugin install skawr --marketplace LuqtahTech/skawr-claude-plugin
```

## Requirements

A SKAWR account with at least one store. Start a free trial at https://skawr.com/search. The first time Claude uses a SKAWR tool, it asks you to sign in with your SKAWR account.

## What the plugin connects to and sends

The plugin declares one remote MCP server, `https://mcp.skawr.com/mcp`, run by SKAWR. Sign-in uses OAuth with your SKAWR account; the plugin stores no password or key. Claude sends that server the tool calls it makes, such as the store and date range for a report, or a search rule you asked for. The server returns data for stores your account can see. The plugin itself runs no local code, has no hooks, and sends nothing anywhere else.

## What the connector can do in your name

Most tools only read: search performance, catalogue health, analytics, SkawrBot conversations, settings, plan usage, invoices, the team and API keys (as metadata, never a key). The tools below change things. Every one of them returns a preview and a link first, and nothing happens until an owner or admin of the store approves it in the SKAWR dashboard. Claude cannot approve a change itself.

**Publish to your live storefront**

- Create, edit, schedule, switch on or off SkawrBars (`create_skawr_bar`, `update_skawr_bar`, `set_skawr_bar_active`).
- Change what SkawrBot says and does: greeting, suggested questions, FAQ answers, what it can do, when it hands over to a person, and switch it on or off (`update_skawrbot`, `update_skawrbot_actions`, `update_skawrbot_handoff`, `set_skawrbot_enabled`), and switch the shopping assistant on or off (`set_shopping_assistant`).
- Add or edit search rules: pin, show first or last, hide, synonyms, redirects (`create_search_rule`, `update_search_rule`).
- Change the search page, where sold-out products go, and the recommendation rows (`update_search_experience`, `set_sold_out_policy`, `update_recommendation_placements`).

**Delete**

- Delete a search rule or a SkawrBar (`delete_search_rule`, `delete_skawr_bar`).
- Revoke an API key or remove a team member (`revoke_api_key`, `remove_team_member`).
- Close the SKAWR account (`request_account_deletion`): search and API keys stop at once and all data is deleted after a grace period, which the owner can cancel until then. The owner must also type the store's name in the dashboard.
- Re-read the whole catalogue from Salla, Shopify or Zid (`start_catalogue_resync`), which cannot be undone.

**Send email**

- Email an invitation to join the store's team, or send it again (`invite_team_member`, `resend_team_invite`).
- Turn each SKAWR email notification to the store on or off (`set_notification_preference`).

**Pay**

- Upgrade or downgrade the SKAWR plan, switch between monthly and annual billing, cancel at the end of the period, or reactivate (`change_plan`, `switch_billing_interval`, `cancel_plan`, `reactivate_plan`). An upgrade takes effect now, prorated, and a downgrade at the end of the period; the preview shows the exact price change. The connector never takes or reads card details; `payment_method_link` only gives the billing page.

**Change access**

- Invite someone as admin or viewer, change a member's role, or remove them (`invite_team_member`, `change_team_member_role`, `remove_team_member`).
- Create, rotate or revoke API keys, and set which sites a public key works on (`create_api_key`, `rotate_api_key`, `revoke_api_key`, `set_api_key_origins`). A new key is shown only to the owner in the dashboard, never to Claude.

**Other**

- Set the store's time zone (`set_store_timezone`), and undo an applied change within 24 hours (`undo_change`).

Plan, team, API key and account changes are for the store's owner only, and apply only after the owner signs in again. The connector cannot transfer ownership, change a sign-in email, password or two-step sign-in, or change how search ranks.

## Privacy and support

- Privacy policy: https://skawr.com/privacy
- Terms: https://skawr.com/terms
- Documentation: https://skawr.com/search/ai-assistants
- Support: https://skawr.com/support or support@skawr.com

## License

MIT, see `LICENSE`.
