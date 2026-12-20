---
name: fix-catalogue
description: Check a SKAWR store's catalogue for products shoppers cannot find or that show badly (missing images or prices, not yet searchable, stale stock), explain why, and start a resync when the last sync did not finish. Use when the merchant asks why a product is missing from search, why results look wrong or out of date, or whether the catalogue is healthy.
---

# Fix the catalogue

## Steps

1. Call `catalogue_health` for the store. Note products missing an image or a price, products not yet searchable by meaning, and when the catalogue was last updated.
2. Call `catalogue_sync_status` to see whether the last full sync finished, failed or stopped part way.
3. Call `catalogue_update_log` to see what the store's platform (Salla, Shopify or Zid) sent in the last 7 days, and how much of it was applied.
4. If the merchant named a product, call `find_products` to check whether SKAWR has it and how it is stored.
5. Explain what you found in plain words, sorted by what costs sales:
   - **Missing from search:** the platform never sent it, an update was not applied, or the sync stopped. Say which.
   - **Shows badly:** no image or no price. These are fixed in the store's own platform admin, not in SKAWR; say so and name the products.
   - **Not yet searchable by meaning:** new products waiting to be processed. This usually clears on its own; say when to check again.
6. Propose a resync only when the sync did not finish or many updates were not applied. Call `start_catalogue_resync`; it returns a preview saying which kind of run it is and when the next is allowed. Show that and ask the merchant to approve it at the `review_url` in the SKAWR dashboard.

## Rules

- A resync can run once a day, with a retry within 12 hours after one that did not finish. It cannot be undone, and it does not fix missing images or prices. Do not propose it as a general fix.
- Never say the resync has started until the merchant says they approved it.
- Keep product titles exactly as stored. When a tool returns no data, say so.
