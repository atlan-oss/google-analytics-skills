# Ecommerce and Key Events — GA4 Reference

Read on demand when verifying exact GA4 Data API ecommerce and key-event field names.

## Order-Level vs Item-Level Field Separation

| Level | Dimensions | Metrics | Notes |
| :--- | :--- | :--- | :--- |
| Session / Order | `sessionDefaultChannelGroup`, `deviceCategory`, `landingPage`, `transactionId` | `sessions`, `transactions`, `ecommercePurchases`, `purchaseRevenue`, `totalRevenue`, `averagePurchaseRevenue`, `purchaserConversionRate` | `transactions` = distinct order count (`transaction_id`); `purchaseRevenue` excludes tax/shipping depending on tag config |
| Item / Merchandising | `itemId`, `itemName`, `itemBrand`, `itemCategory`, `itemCategory2` | `itemsViewed`, `itemsAddedToCart`, `itemsCheckedOut`, `itemsPurchased`, `itemRevenue`, `cartToViewRate`, `purchaseToViewRate` | Item-scoped! `itemsPurchased` counts **units**, not orders; do not divide `purchaseRevenue` by `itemsPurchased` for order AOV |
| Key Events | `eventName`, `isKeyEvent` | `keyEvents`, `sessionKeyEventRate`, `userKeyEventRate`, `eventValue` | `conversions` was renamed to `keyEvents` in GA4; always slice by `eventName` when multiple key events exist |

## Funnel & Cohort Boundaries

- Standard Data API `runReport` returns **aggregate** event/item counts, not ordered user sequences.
- For strict step-by-step drop-off (`view_item` → `add_to_cart` → `begin_checkout` → `purchase`), use **GA4 UI → Explore → Funnel Exploration** or **BigQuery raw event export**.
