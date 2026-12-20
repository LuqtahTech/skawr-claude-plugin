---
name: plan-a-promotion
description: Plan a sale, launch or season (Ramadan, Eid, White Friday, National Day, back to school) on a SKAWR store, then set it up with a scheduled SkawrBar, products shown first for the searches that matter, and recommendation rows, each sent for the merchant's approval. Use when the merchant wants to promote products, run a sale or prepare the store for an occasion.
---

# Plan a promotion

## Steps

1. Ask only what you cannot find yourself: what is promoted, the offer, the start and end dates, and the page the offer lives on (for example `/sale`).
2. Read the store:
   - `find_products` for the promoted products, and say their titles back to confirm them.
   - `search_performance` for the searches shoppers already use for those products, including searches that found nothing.
   - `settings_overview` for existing SkawrBars, and `list_search_rules` and `recommendation_settings` for what is already set.
3. Propose one plan as a short table:
   - **SkawrBar:** title, one line of body, button text and the offer page, start and end dates so it switches on and off by itself. Write it in the store's language; a Saudi store usually needs Arabic first.
   - **Search rules:** for the few searches that matter, show the promoted products first, with an end date in mind. Add a synonym when shoppers use a word the products do not.
   - **Recommendations:** turn on or rename a row only when it helps the promotion.
4. When the merchant agrees, call `create_skawr_bar` with `starts_at` and `ends_at`, then `create_search_rule` for each rule, then `update_recommendation_placements` if needed. Each returns a preview and a `review_url`. Show the previews together and ask the merchant to approve them in the SKAWR dashboard.
5. After the promotion ends, offer to remove the rules with `delete_search_rule` and to report results with the `store-report` skill for the promotion's dates.

## Rules

- A change never applies from Claude. Never say the promotion is live until the merchant says they approved it; `recent_changes` lists what was applied, and `undo_change` reverses a change within 24 hours.
- The bar's button may only link to the store's own site or a storefront path.
- Do not promise discounts or prices in the bar that the merchant did not give you.
- Search ranking itself is tuned automatically; rules are the merchant's business choices.
