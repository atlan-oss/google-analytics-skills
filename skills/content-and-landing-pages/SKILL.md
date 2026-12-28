---
name: content-and-landing-pages
description: Evaluate GA4 landing pages, blog articles, content decay, and 404/exit bottlenecks. Use when the user asks for top pages, top landing pages, trending pages, content performance, declining articles, scroll engagement, or 404 pages in GA4.
---

# Content and Landing Pages

Pair entry volume with post-click engagement and conversion, and normalize URL fragmentation.

## The core rule

**Rank entry performance on `landingPage` (not `screenPageViews` alone) and pair volume with post-click quality.** High pageviews on navigation hubs or `?utm` query variants mask failing entry pages, while decaying articles hide in period-over-period landing-page deltas.

Workflow: `choose entry (landingPage) vs consumption (pagePath)` → `normalize query-string fragmentation` → `pair sessions with engagementRate & keyEvents` → `flag decay or 404 spikes` → `run Verify`.

## Data access

Before the first pull, check which GA4 sources this conversation has.

1. **Use a GA4 tool if one is available.** Any GA4 or Google Analytics connector or MCP server that can list properties or run reports counts. If more than one is available, ask the user which to use.
2. **If none is available, say so and use `ga4-setup-check`.** Do not estimate numbers. That skill shows the user how to add GA4 access on their surface. If the user pastes or uploads a GA4 export that covers this skill's metrics, dimensions and date windows, continue on that data.
3. **Do not connect, install or configure anything yourself.** Setup is the user's choice.

## Mechanics

1. **Entry vs consumption dimension split.**
   - *Acquisition / SEO landing evaluation*: use `landingPage` (strips query strings) or `landingPagePlusQueryString` paired with `sessions`, `engagementRate`, `bounceRate`, `keyEvents`.
   - *In-site reading depth*: use `pagePath` paired with `screenPageViews`, `activeUsers`, `userEngagementDuration`, `scrolledUsers`.
2. **Collapse query-string fragmentation.** If `/pricing?fbclid=...` and `/pricing?utm_source=...` split one page into 20 rows under `landingPagePlusQueryString`, switch to `landingPage` or `pagePath` before ranking top content.
3. **Volume × Quality quadrant.** Classify landing pages into: (a) *Stars* (high `sessions`, above-median `engagementRate` & `keyEvents/session`), (b) *Leaky Giants* (top-20% `sessions`, bottom-quartile `engagementRate` or 0 `keyEvents`), (c) *Hidden Gems* (low `sessions`, top-quartile `keyEvents/session`).
4. **Content decay & 404 check.** For declining pages, pull 28d vs prior 28d (or 90d weekly) filtered by `sessionDefaultChannelGroup = 'Organic Search'`. For 404s, filter `pageTitle` containing `"Not Found"` / `"404"` and cross-check `pageReferrer` + `landingPage`.

## Saved work

- **Before pulling data:** if the project folder has `.ga4-skills/`, use the `saved-work` skill to reuse its settings and compare with the last report.
- **After an answer with numbers from the user's data:** make this the last line, once in a conversation. Ask it too when the data has gaps or you list next steps: "Want me to keep this report and its settings in your project for next time?" Save only on a yes, with `saved-work`. Skip the question where files do not last.

## Verify

- Entry analysis uses `landingPage`/`landingPagePlusQueryString`; reading analysis uses `pagePath`
- Query-parameter URL splits (`?fbclid`, `?utm_*`) are collapsed or explicitly noted
- Every top-page table includes at least one quality or outcome metric (`engagementRate`, `averageSessionDuration`, or `keyEvents`)
- Recommendations distinguish Leaky Giants (fix page/CTA) from Hidden Gems (promote/link internally)
- The last line is the question about keeping the report, unless it was already asked or files do not last

## Do not

- Use `screenPageViews` alone to crown the best SEO or paid landing page
- Treat `/pricing?ref=a` and `/pricing?ref=b` as separate content pieces
- Confuse `bounceRate` (`1 - engagementRate` in GA4) with Universal Analytics single-page bounce

## Example transformations

**Before:** "Your top content is `/` (18,000 views) and `/login` (9,400 views). `/guide/roi-calc` is #19 with only 900 views."

**After:** "Excluding utility/nav hubs (`/`, `/login`), `/guide/roi-calc` ranks #14 in entry sessions (740) but #2 in `keyEvents` (38 conversions, 5.1% rate vs 1.2% site average) — a Hidden Gem to promote. `/blog/trends-2025` is a Leaky Giant: 4,200 organic sessions, 29% `engagementRate`, 2 key events."

**Before:** "We found 15 copies of `/pricing` performing differently."

**After:** "Those 15 rows are `landingPagePlusQueryString` variants (`?utm_campaign=...`, `?gclid=...`). Aggregated on `landingPage`, `/pricing` received 3,840 sessions, 68.4% `engagementRate`, and 194 `form_submit` key events."
