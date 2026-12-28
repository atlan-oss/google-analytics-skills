---
name: bot-and-spam-filtering
description: Detect, fingerprint, and isolate bot floods, headless scrapers, and direct-traffic spam in Google Analytics 4. Use when the user sees unexplained Direct spikes, near-zero engagement surges, suspicious city traffic, or asks to exclude bots from WAU/MAU or landing-page reports.
---

# Bot and Spam Filtering

Quarantine non-human bursts via behavioral fingerprinting and always show both raw and clean totals.

## The core rule

**Confirm non-human traffic with at least three independent behavioral signals before excluding it, and report both raw and cleaned baselines.** Never silently delete rows or mislabel a real marketing spike as bots from one metric alone.

Workflow: `spot anomalous Direct/Referral surge` → `check 3-signal bot fingerprint` → `isolate affected dimension slice` → `report raw + filtered numbers` → `run Verify`.

## Data access

Before the first pull, check which GA4 sources this conversation has.

1. **Use a GA4 tool if one is available.** Any GA4 or Google Analytics connector or MCP server that can list properties or run reports counts. If more than one is available, ask the user which to use.
2. **If none is available, say so and use `ga4-setup-check`.** Do not estimate numbers. That skill shows the user how to add GA4 access on their surface. If the user pastes or uploads a GA4 export that covers this skill's metrics, dimensions and date windows, continue on that data.
3. **Do not connect, install or configure anything yourself.** Setup is the user's choice.

## Mechanics

1. **Three-signal bot fingerprint.** A traffic slice is non-human only when **≥3** hold simultaneously:
   - `engagementRate < 5%` (or `bounceRate > 95%`)
   - `averageSessionDuration < 5` seconds
   - `keyEvents = 0` across ≥100 sessions
   - Concentrated in 1–2 cloud/ISP cities (`Ashburn`, `Boardman`, `Council Bluffs`, `Singapore`, `(not set)`) or `screenResolution` like `800x600` / `(not set)`
   - Skewed >90% toward `Direct` landing on `/` or one endpoint
2. **Verify against `Organic Search` and high-intent pages.** Real outages or PR spikes move referral/organic or specific content pages with normal engagement (`>40%`), never exclusively zero-second `Direct` hits on `/`.
3. **Dual reporting rule.** Output two rows for headline KPIs (`Sessions`, `WAU`, `Engagement Rate`, `Key Event Rate`): **Raw GA4** and **Bot-Excluded Estimate** (explicitly naming the excluded slice, e.g., `Direct + city = Ashburn + engagement < 5%`).
4. **Fix at the source.** Note that GA4 automatically filters known IAB bots/spiders, so surviving spikes indicate custom headless scrapers, synthetic monitors, or unexcluded internal QA.

## Saved work

- **Before pulling data:** if the project folder has `.ga4-skills/`, use the `saved-work` skill to reuse its settings and compare with the last report.
- **After an answer with numbers from the user's data:** make this the last line, once in a conversation. Ask it too when the data has gaps or you list next steps: "Want me to keep this report and its settings in your project for next time?" Save only on a yes, with `saved-work`. Skip the question where files do not last.

## Verify

- At least 3 behavioral signals are cited before classifying traffic as bots
- Excluded dimension/filter slice is explicitly stated
- Both raw GA4 totals and bot-excluded totals are presented side by side
- Non-bot channels (`Organic Search`, `Paid Search`) are checked to confirm core demand is intact
- The last line is the question about keeping the report, unless it was already asked or files do not last

## Do not

- Label a legitimate product launch or PR surge as bots solely because `Direct` spiked
- Silently strip rows from a report without showing the raw baseline and exclusion criteria
- Confuse GA4 thresholded/sampled rows with bot traffic

## Example transformations

**Before:** "Active users jumped +90% this week to 18,400, and engagement rate collapsed to 28% — our site broke!"

**After:** "Raw `totalUsers` rose to 18,400, driven by 9,200 `Direct` sessions from `Boardman` and `Ashburn` on `/` with `1.4% engagementRate`, `0.8s` average duration, and `0 keyEvents`. **Bot-excluded baseline:** 9,200 users (+3.1% WoW), `62.4% engagementRate`, and 194 key events — core site health is normal."

**Before:** "Exclude bots from WAU and MAU."

**After:** "GA4 Data API cannot filter out individual sessions retroactively inside `active7DayUsers` without a custom dimension, so we isolate the bot signature (`Direct` + `city IN [Ashburn, Council Bluffs]` = 3,100 non-engaged users) alongside raw WAU (11,400) for an adjusted active estimate of ~8,300."
