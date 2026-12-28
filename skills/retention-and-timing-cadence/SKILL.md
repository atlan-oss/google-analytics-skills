---
name: retention-and-timing-cadence
description: Analyze new vs returning users, active-user stickiness (DAU/WAU/MAU), and weekday/hour traffic rhythms in Google Analytics 4. Use when the user asks about returning user share, retention, stickiness, day-of-week patterns, or peak hours.
---

# Retention and Timing Cadence

Prevent `new + returning` double-counting, normalize weekday/hour cycles, and route true cohort retention cleanly.

## The core rule

**Never add `newUsers + returningUsers` to equal `totalUsers` over a multi-day span, and never confuse aggregate returning-user share with true cohort retention.** A single user visiting on Day 1 and returning on Day 4 counts in both buckets within the same window.

Workflow: `separate multi-day overlap vs single-day` → `compute stickiness ratios cleanly` → `normalize dayOfWeek/hour profiles` → `route cohort curves to Explore/BigQuery` → `run Verify`.

## Data access

Before the first pull, check which GA4 sources this conversation has.

1. **Use a GA4 tool if one is available.** Any GA4 or Google Analytics connector or MCP server that can list properties or run reports counts. If more than one is available, ask the user which to use.
2. **If none is available, say so and use `ga4-setup-check`.** Do not estimate numbers. That skill shows the user how to add GA4 access on their surface. If the user pastes or uploads a GA4 export that covers this skill's metrics, dimensions and date windows, continue on that data.
3. **Do not connect, install or configure anything yourself.** Setup is the user's choice.

## Mechanics

1. **The `new + returning > totalUsers` invariant.** Over any window >1 day, `newUsers + returning` (`newVsReturning = 'returning'`) exceeds `totalUsers` because first-time visitors who return within the same window belong to both segments. Always use `totalUsers` as the denominator for `returning_share` or report `newUsers / totalUsers` explicitly.
2. **Stickiness ratios (`DAU / WAU`, `DAU / MAU`).** Use GA4's rolling active-user metrics (`active1DayUsers`, `active7DayUsers`, `active28DayUsers`) rather than raw `sessions / totalUsers`. State clearly whether `DAU` is the single-day average across the period.
3. **Weekday & hour-of-day normalization.** Pull `dayOfWeek` (`0` = Sunday .. `6` = Saturday) or `hour` (`00..23`) over at least **28 complete days** (4 full cycles) so one outlier campaign day does not skew peak-hour conclusions. Always state the property's configured **reporting timezone** (`UTC`, `IST`, etc.).
4. **Cohort API boundary.** Aggregate Data API reports cannot compute true Day-N / Week-N cohort survival curves (`Week 0 -> Week 1 -> Week 4` retention). Flag this boundary and direct true cohort retention questions to **GA4 Explore → Cohort Exploration** or BigQuery.

## Saved work

- **Before pulling data:** if the project folder has `.ga4-skills/`, use the `saved-work` skill to reuse its settings and compare with the last report.
- **After an answer with numbers from the user's data:** make this the last line, once in a conversation. Ask it too when the data has gaps or you list next steps: "Want me to keep this report and its settings in your project for next time?" Save only on a yes, with `saved-work`. Skip the question where files do not last.

## Verify

- Report does not sum `newUsers + returningUsers` into `totalUsers` for multi-day windows
- Returning-user metrics state the exact denominator (`totalUsers` vs `sessions`)
- Day-of-week / hourly distributions span ≥28 days and state the property timezone
- Week-N cohort survival requests are routed honestly to GA4 Explore / BigQuery
- The last line is the question about keeping the report, unless it was already asked or files do not last

## Do not

- Claim "35% + 75% = 110% users — GA4 data is corrupted" on `newVsReturning` splits
- Declare Tuesday peak traffic from a single 7-day sample
- Fabricate a Week-1 / Week-4 retention curve from aggregate `newVsReturning` totals

## Example transformations

**Before:** "We had 6,000 new users and 3,500 returning users this month, so total users are 9,500 (37% returning)."

**After:** "`totalUsers` for the 28-day window is **8,100** (`6,000 newUsers` + `3,500 returning`, meaning ~1,400 users visited first and returned within the same 28-day window). Returning-session share is `44%` of total sessions, and `newUsers` conversion rate is `1.4%` vs `3.9%` for returning visitors."

**Before:** "Peak traffic is Wednesday at 14:00."

**After:** "Across 4 complete weeks (28 days, property timezone `America/New_York`), peak engagement occurs Tue–Thu between `10:00–15:00` local time (2.1× weekend hourly volume), while Sunday `20:00–22:00` shows the highest `sessionKeyEventRate` (`3.2%`)."
