---
name: channel-and-utm-roi
description: Audit GA4 acquisition channels, UTM campaigns, unassigned traffic, and paid ROI reconciliation. Use when the user asks about traffic sources, channel mix, UTM campaign performance, unassigned/direct leakage, ROAS, or why GA4 numbers differ from Meta or Google Ads.
---

# Channel and UTM ROI

Enforce scope alignment, surface UTM leakage, and reconcile GA4 attribution against ad platforms.

## The core rule

**Never mix attribution scopes in one query, and always audit `Unassigned` and `(not set)` before ranking campaigns.** Blending `firstUser*` dimensions with `session*` metrics breaks attribution logic, while broken UTMs hide paid conversions inside `Unassigned` or `Direct`.

Workflow: `pick one scope (session vs firstUser)` → `quantify Unassigned/(not set) share` → `evaluate campaign efficiency by keyEvents & revenue` → `flag ad-platform reconciliation gaps` → `run Verify`.

## Data access

Before the first pull, check which GA4 sources this conversation has.

1. **Use a GA4 tool if one is available.** Any GA4 or Google Analytics connector or MCP server that can list properties or run reports counts. If more than one is available, ask the user which to use.
2. **If none is available, say so and use `ga4-setup-check`.** Do not estimate numbers. That skill shows the user how to add GA4 access on their surface. If the user pastes or uploads a GA4 export that covers this skill's metrics, dimensions and date windows, continue on that data.
3. **Do not connect, install or configure anything yourself.** Setup is the user's choice.

## Mechanics

1. **Lock attribution scope.**
   - *Campaign / traffic ROI*: use `sessionDefaultChannelGroup`, `sessionSource`, `sessionMedium`, `sessionCampaignName`.
   - *New-user acquisition*: use `firstUserDefaultChannelGroup`, `firstUserSource`, `firstUserMedium`.
   - Never pair `firstUserSource` with `sessions` or `sessionDefaultChannelGroup` with `newUsers` without explicitly noting scope mixing.
2. **Unassigned & `(not set)` threshold.** Calculate `% of sessions` and `% of keyEvents` in `Unassigned` or `(not set)`. If >5% of sessions or >10% of keyEvents fall there, inspect `sessionSource` + `sessionMedium` pairs violating GA4 default channel rules (e.g., `utm_medium=paid` instead of `cpc`/`paid_social`).
3. **Zero-row campaign filter guard.** Campaign filters fail silently (0 rows) on case sensitivity, trailing whitespace, or auto-tagged `Google Ads` campaign names vs `utm_campaign`. Verify exact `sessionCampaignName` values unfiltered before filtering.
4. **Ad-platform reconciliation rules.** When comparing GA4 vs Meta Ads or Google Ads, explicitly account for: (a) GA4 data-driven / last-click attribution vs Meta 7-day click / 1-day view, (b) conversion timestamp (click time in ads vs event time in GA4), and (c) Safari ITP / cookie consent loss.

## Saved work

- **Before pulling data:** if the project folder has `.ga4-skills/`, use the `saved-work` skill to reuse its settings and compare with the last report.
- **After an answer with numbers from the user's data:** make this the last line, once in a conversation. Ask it too when the data has gaps or you list next steps: "Want me to keep this report and its settings in your project for next time?" Save only on a yes, with `saved-work`. Skip the question where files do not last.

## Verify

- All acquisition dimensions share a single scope (`session*` or `firstUser*`)
- `Unassigned` / `(not set)` share of sessions and `keyEvents` is reported
- Campaign ranking includes quality/outcome (`engagedSessions`, `keyEvents`, `purchaseRevenue`), not clicks/sessions alone
- Any GA4 vs Meta/Google Ads comparison names attribution-window and consent-loss gaps
- The last line is the question about keeping the report, unless it was already asked or files do not last

## Do not

- Declare a campaign "returned 0 conversions" without checking unfiltered `sessionCampaignName` spelling and `Unassigned`
- Compare GA4 last-click conversions 1:1 against Meta view-through conversions as an error
- Rank channels by raw `sessions` without `keyEvents` or `engagementRate`

## References

For exact GA4 scope-compatible dimension/metric pairs and Default Channel Group regex rules, read `references/REFERENCE.md` on demand.

## Example transformations

**Before:** "Campaign `Frühjahr 2026` had 0 sessions and 0 conversions, so it failed."

**After:** "Exact filter `sessionCampaignName = 'Frühjahr 2026'` returned 0 rows. Unfiltered `sessionCampaignName` shows `fruehjahr_2026` (lowercase + underscore) with 4,120 sessions and 86 key events, plus 310 sessions misrouted to `Unassigned` due to `utm_medium=social-paid`."

**Before:** "Meta Ads says 140 purchases, GA4 says 62 purchases — GA4 tracking is broken by 56%."

**After:** "GA4 recorded 62 last-click `Paid Social` purchases, while Meta reports 140 across 7d-click + 1d-view. Check assisted/cross-channel paths and `Direct` purchases with iOS Safari share before concluding tracking broke."
