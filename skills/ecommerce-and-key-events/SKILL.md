---
name: ecommerce-and-key-events
description: Analyze GA4 ecommerce revenue, purchase funnels, key events, and lead conversion rates accurately. Use when the user asks about revenue, AOV, checkout drop-off, purchases, form submissions, or which events are marked as key events in GA4.
---

# Ecommerce and Key Events

Keep item-scoped metrics out of session totals, honor GA4 Key Events, and respect API funnel limits.

## The core rule

**Separate session-scoped `keyEvents` from item-scoped `items*` metrics, and never fabricate step-by-step sequence funnels from aggregate Data API rows.** Mixing item and session scopes inflates counts or throws incompatibilities, while aggregate counts cannot measure ordered user drop-off.

Workflow: `confirm event & key-event names` → `separate session vs item scope` → `compute AOV & conversion ratios cleanly` → `route true step funnels to Explore/BigQuery` → `run Verify`.

## Data access

Before the first pull, check which GA4 sources this conversation has.

1. **Use a GA4 tool if one is available.** Any GA4 or Google Analytics connector or MCP server that can list properties or run reports counts. If more than one is available, ask the user which to use.
2. **If none is available, say so and use `ga4-setup-check`.** Do not estimate numbers. That skill shows the user how to add GA4 access on their surface. If the user pastes or uploads a GA4 export that covers this skill's metrics, dimensions and date windows, continue on that data.
3. **Do not connect, install or configure anything yourself.** Setup is the user's choice.

## Mechanics

1. **Discover exact event names first.** Never guess `form_submit`, `sign_up`, `lead`, or `GEE_sent`. Inspect distinct `eventName` and `isKeyEvent` (or `keyEvents > 0` across `eventName`) before filtering.
2. **GA4 Key Events vs UA Conversions.** GA4 replaced UA Goals/Conversions with `keyEvents` and `sessionKeyEventRate` / `userKeyEventRate`. Report the exact key event count per `eventName` when multiple key events exist — summing `page_view` + `purchase` into one total `keyEvents` number is meaningless.
3. **Item-scope boundary.**
   - *Storefront totals*: `sessions`, `transactions` (or `ecommercePurchases`), `purchaseRevenue`, `averagePurchaseRevenue` (`purchaseRevenue / transactions`).
   - *Product merchandising*: `itemName`, `itemCategory` with `itemsViewed`, `itemsAddedToCart`, `itemsCheckedOut`, `itemsPurchased`, `itemRevenue`. Never join `itemName` with session-level `sessions` expecting funnel rates.
4. **Aggregate funnel honesty.** Via the standard GA4 Data API, `itemsViewed → itemsAddedToCart → itemsPurchased` (or event counts `view_item → add_to_cart → begin_checkout → purchase`) shows *aggregate ratio*, not strict sequential session drop-off. State this caveat and point to **GA4 Explore → Funnel Exploration** or **BigQuery** for exact ordered step conversion.

## Saved work

- **Before pulling data:** if the project folder has `.ga4-skills/`, use the `saved-work` skill to reuse its settings and compare with the last report.
- **After an answer with numbers from the user's data:** make this the last line, once in a conversation. Ask it too when the data has gaps or you list next steps: "Want me to keep this report and its settings in your project for next time?" Save only on a yes, with `saved-work`. Skip the question where files do not last.

## Verify

- Filtered `eventName` values were verified against actual property events (not assumed)
- Multiple key events are broken down by `eventName` rather than blindly summed
- `itemRevenue` / `itemsPurchased` are not mislabeled as total order `transactions` or `purchaseRevenue`
- Any step-by-step funnel ratio states whether it is aggregate event ratios vs ordered Explore/BigQuery funnel
- The last line is the question about keeping the report, unless it was already asked or files do not last

## Do not

- Sum unrelated key events (`scroll` + `purchase`) into a single "conversion rate"
- Treat `itemsPurchased` (unit quantity, e.g. 3 shirts) as `transactions` (1 order)
- Claim an ordered user-journey drop-off rate from aggregate `runReport` event totals

## References

For exact GA4 Data API ecommerce & key-event field mappings, read `references/REFERENCE.md` on demand.

## Example transformations

**Before:** "Your conversion rate is 14.2% (1,420 conversions / 10,000 sessions) and checkout drop-off is 62%."

**After:** "The 1,420 `keyEvents` total combines `scroll_90` (1,100), `generate_lead` (240), and `purchase` (80). True lead rate is **2.4%** and purchase rate is **0.8%** of sessions. Aggregate event counts show 210 `begin_checkout` vs 80 `purchase` (38% aggregate completion); run GA4 Explore → Funnel Exploration for exact sequential step drop-off."

**Before:** "Revenue per order (AOV) is $42 (`purchaseRevenue` / `itemsPurchased`)."

**After:** "Order AOV is **$96.00** (`$19,200 purchaseRevenue / 200 transactions`), whereas revenue per unit sold is `$42.00` across `457 itemsPurchased` (average 2.29 items/order)."
