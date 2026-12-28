---
name: release-and-experiment-impact
description: Evaluate before-and-after impact of website releases, UI changes, pricing tests, and live product experiments in Google Analytics 4. Use when the user asks to measure a release, redesign, live-chat test, title change, or A/B rollout impact in GA4.
---

# Release and Experiment Impact

Isolate the treated page family, verify denominator stability, and control for channel mix shifts before calling a winner.

## The core rule

**Never declare a release or experiment a win or loss on site-wide session averages.** Isolate the exact landing-page or event slice changed, compare equal-weekday settled pre/post windows, and check whether channel mix or denominator volume shifted independently.

Workflow: `define release date & treated URL/event slice` → `check denominator & tracking stability` → `compare equal-N pre/post by channel` → `check lagging conversion maturity` → `run Verify`.

## Data access

Before the first pull, check which GA4 sources this conversation has.

1. **Use a GA4 tool if one is available.** Any GA4 or Google Analytics connector or MCP server that can list properties or run reports counts. If more than one is available, ask the user which to use.
2. **If none is available, say so and use `ga4-setup-check`.** Do not estimate numbers. That skill shows the user how to add GA4 access on their surface. If the user pastes or uploads a GA4 export that covers this skill's metrics, dimensions and date windows, continue on that data.
3. **Do not connect, install or configure anything yourself.** Setup is the user's choice.

## Mechanics

1. **Exclude release day (`T0`) and lag.** Treat `T0` (deploy day) as a split boundary; compare `[T0 - N .. T0 - 1]` against `[T0 + 1 .. T0 + N]` where `N` is a multiple of 7 (minimum 7 full days, ideally 14–28).
2. **Isolate the treated surface.** Filter `landingPage` or `pagePath` to the exact templates modified (e.g., `/pricing`, `/checkout`, `/blog/*`), alongside a **non-treated control slice** (e.g., `/docs/*` or unrelated pages) to catch site-wide seasonality.
3. **Denominator & tag-health check.** Verify that `sessions`, `page_view`, and baseline `scroll` / `user_engagement` events on the treated slice did not jump or crash simultaneously at `T0` due to a broken tag, consent banner, or bot burst.
4. **Control for channel mix.** Slice pre/post deltas by `sessionDefaultChannelGroup`. A `+15%` conversion rate lift after pausing a low-intent `Paid Social` campaign is channel-mix shift, not page improvement.

## Saved work

- **Before pulling data:** if the project folder has `.ga4-skills/`, use the `saved-work` skill to reuse its settings and compare with the last report.
- **After an answer with numbers from the user's data:** make this the last line, once in a conversation. Ask it too when the data has gaps or you list next steps: "Want me to keep this report and its settings in your project for next time?" Save only on a yes, with `saved-work`. Skip the question where files do not last.

## Verify

- Pre and post windows are equal-N, weekday-matched, and exclude `T0` deploy day and incomplete today
- Treated URL/event slice is compared alongside an untreated control slice or channel breakdown
- Denominator stability (`sessions` / tag continuity) is verified before attributing KPI changes to the release
- Sample sizes (`sessions` and `keyEvents`) are reported alongside percentage deltas
- The last line is the question about keeping the report, unless it was already asked or files do not last

## Do not

- Call an A/B test or UI change a winner after 24–48 hours of noisy data
- Attribute a channel-mix shift (e.g., paid campaign paused) to a landing-page redesign
- Average pre/post site-wide metrics when only one page template changed

## Example transformations

**Before:** "After turning off live chat on Nov 10, site conversion rate rose +18% (from 1.7% to 2.0%), so removing live chat worked!"

**After:** "Comparing 14 settled days post-change (Nov 11–24) vs matched prior 14 days (Oct 27–Nov 9), overall conversion rose +18%, **but** `Paid Social` (0.4% CVR) dropped by 4,200 sessions on Nov 11 due to a paused campaign. Within `Organic Search` on treated `/pricing` + `/checkout` pages (vs untreated `/blog/*` control), `sessionKeyEventRate` moved `2.8% -> 2.9%` (+3.6%, n=190 vs 196 key events) — inconclusive / neutral."

**Before:** "The new onboarding release doubled signups yesterday."

**After:** "Yesterday (`T0`) shows `sign_up` up +95% while `sessions` stayed flat, because `sign_up` was newly promoted from `form_submit` firing on button click rather than server confirmation. Compare confirmed `account_created` events across 7 settled days before calling lift."
