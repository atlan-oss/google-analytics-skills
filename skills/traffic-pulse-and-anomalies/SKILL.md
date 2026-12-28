---
name: traffic-pulse-and-anomalies
description: Diagnose Google Analytics 4 traffic spikes, drops, and daily baseline anomalies without false alarms. Use when the user asks for a daily brief, weekly traffic overview, traffic trend, or asks why sessions, users, or conversions spiked or dropped.
---

# Traffic Pulse and Anomalies

Isolate real demand shifts from processing lag, weekday seasonality, and single-metric noise.

## The core rule

**Never declare a traffic spike or drop from a single metric or an incomplete day.** Measure volume (`sessions`, `totalUsers`) alongside quality (`engagementRate`, `keyEvents`) across complete days, then fingerprint whether the shift is sudden, gradual, or a tracking step-change.

Workflow: `exclude incomplete/lagged days` → `pair volume with quality vs prior matched period` → `isolate driving channel` → `classify temporal pattern` → `run Verify`.

## Data access

Before the first pull, check which GA4 sources this conversation has.

1. **Use a GA4 tool if one is available.** Any GA4 or Google Analytics connector or MCP server that can list properties or run reports counts. If more than one is available, ask the user which to use.
2. **If none is available, say so and use `ga4-setup-check`.** Do not estimate numbers. That skill shows the user how to add GA4 access on their surface. If the user pastes or uploads a GA4 export that covers this skill's metrics, dimensions and date windows, continue on that data.
3. **Do not connect, install or configure anything yourself.** Setup is the user's choice.

## Mechanics

1. **Exclude partial "today" and lag.** End standard baselines at `yesterday` (or `2daysAgo` for conversion/revenue stability); GA4 standard processing takes 24–48 hours. Never compare today-so-far against a full yesterday.
2. **Minimum 3-metric pulse.** Pull `sessions`, `totalUsers`, `engagedSessions` (or `engagementRate`), and `keyEvents` together. A session drop paired with rising `engagementRate` means low-intent traffic vanished, not core demand.
3. **Matched-weekday baseline.** Compare 7, 14, or 28 complete days against the immediately preceding span of equal length and identical weekday composition (never Mon–Sun vs Tue–Mon).
4. **Channel decomposition before conclusions.** Slice by `sessionDefaultChannelGroup` across `date` to find which channel accounts for ≥50% of the absolute delta.
5. **Three-pattern fingerprint.**
   - *Single-day spike with `engagementRate < 10%`* → bot/scraper burst (escalate to `bot-and-spam-filtering`).
   - *Vertical simultaneous drop across all channels on one date* → tag/consent-mode breakage, not market demand.
   - *Multi-week gradual slope in one channel* → SEO decay, campaign fatigue, or seasonal drift.

## Saved work

- **Before pulling data:** if the project folder has `.ga4-skills/`, use the `saved-work` skill to reuse its settings and compare with the last report.
- **After an answer with numbers from the user's data:** make this the last line, once in a conversation. Ask it too when the data has gaps or you list next steps: "Want me to keep this report and its settings in your project for next time?" Save only on a yes, with `saved-work`. Skip the question where files do not last.

## Verify

- Report states exact settled date windows for both current and prior periods
- Report pairs volume deltas with `engagementRate` and `keyEvents`
- Single-channel driver or cross-channel tracking signature is identified with share of total delta
- Weekday mismatch and partial-day lag are absent from calculations
- The last line is the question about keeping the report, unless it was already asked or files do not last

## Do not

- Declare an outage from "today" or the trailing 24h conversion lag window
- Report "traffic dropped X%" without checking whether quality or `keyEvents` dropped proportionally
- Compare a 28-day window to a 30-day calendar month without normalizing daily averages

## Example transformations

**Before:** "Traffic crashed 38% yesterday (from 4,200 sessions Tuesday to 2,600 today). Your site is having a major issue."

**After:** "Excluded today's partial window. Comparing complete Tue–Mon (28,410 sessions, 61.2% engagement, 412 key events) against prior Tue–Mon (29,050 sessions, 60.8% engagement, 405 key events), total volume is flat (-2.2%) and key events rose (+1.7%). No anomaly."

**Before:** "Sessions jumped +64% on Nov 12, so the new blog post went viral."

**After:** "Sessions rose +64% (+3,100) on Nov 12, driven 94% by `Direct` landing on `/` with 2.1% `engagementRate` and 0 `keyEvents`. `Organic Search` and `/blog/*` stayed flat (+1.4%). This fingerprints a non-human traffic burst, not blog virality."
