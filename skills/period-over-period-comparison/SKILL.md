---
name: period-over-period-comparison
description: Structure accurate period-over-period comparisons (WoW, MoM, YoY, pre/post) in Google Analytics 4. Use when the user asks to compare this week vs last week, month over month, year over year, prior period, or before-and-after performance.
---

# Period-over-Period Comparison

Equalize calendar length, weekday balance, and processing maturity before computing deltas.

## The core rule

**Only compare periods with identical day counts, matched weekday structure, and settled data.** Comparing 28 days to 30 days, Sunday-heavy weeks to Monday-heavy weeks, or partial months produces synthetic gains and false regressions.

Workflow: `anchor end date to settled day` → `match day count & weekday alignment` → `compute absolute + relative + rate deltas` → `run Verify`.

## Data access

Before the first pull, check which GA4 sources this conversation has.

1. **Use a GA4 tool if one is available.** Any GA4 or Google Analytics connector or MCP server that can list properties or run reports counts. If more than one is available, ask the user which to use.
2. **If none is available, say so and use `ga4-setup-check`.** Do not estimate numbers. That skill shows the user how to add GA4 access on their surface. If the user pastes or uploads a GA4 export that covers this skill's metrics, dimensions and date windows, continue on that data.
3. **Do not connect, install or configure anything yourself.** Setup is the user's choice.

## Mechanics

1. **Equal-N rule.** Both periods must contain the exact same number of days (`N`). For 7-day, 14-day, or 28-day spans, step back by multiples of 7 so every weekday appears the same number of times.
2. **Calendar-month normalization.** When a user insists on calendar months (e.g., Feb 28d vs Jan 31d, or MTD vs prior full month), report **daily average rates** (`sessions / days`, `revenue / days`) alongside totals, or truncate the prior month to the same day-of-month (`1..D`).
3. **Separate counts from rates.** Never sum or average pre-computed percentages across days. Recompute `engagementRate = engagedSessions / sessions` and `sessionKeyEventRate = keyEvents / sessions` from period sums.
4. **Dual-delta reporting.** State both absolute delta (`+420 sessions`) and relative delta (`+8.4%`), plus baseline denominator size. A `+200%` jump from 2 to 6 conversions is noise, not a trend.
5. **Dual-range single pull.** Where GA4 Data API / MCP supports two `dateRanges` in one request, prefer one paired query over two separate pulls to guarantee identical filters and property state.

## Saved work

- **Before pulling data:** if the project folder has `.ga4-skills/`, use the `saved-work` skill to reuse its settings and compare with the last report.
- **After an answer with numbers from the user's data:** make this the last line, once in a conversation. Ask it too when the data has gaps or you list next steps: "Want me to keep this report and its settings in your project for next time?" Save only on a yes, with `saved-work`. Skip the question where files do not last.

## Verify

- Current and prior windows have identical day counts (or explicitly normalize to daily rates / MTD-matched day index)
- Both windows start and end on complete, non-partial days
- Rates (`engagementRate`, conversion rate, AOV) are recomputed from period sums, not averaged from daily percentages
- Both absolute delta and percentage change are stated for every headline KPI
- The last line is the question about keeping the report, unless it was already asked or files do not last

## Do not

- Compare a 20-day partial month to a full 30-day prior month raw total
- Average daily `engagementRate` percentages instead of dividing `sum(engagedSessions) / sum(sessions)`
- Report percentage deltas without raw numerator/denominator counts

## Example transformations

**Before:** "November traffic is down 35% vs October (19,500 sessions vs 30,000)."

**After:** "Through Nov 20 (20 complete days), sessions are 19,500 (975/day) vs Oct 1–20 at 19,100 (955/day) — up **+2.1% (+400 sessions)** on an apples-to-apples MTD basis. Comparing Nov 1–20 to full 31-day October caused the apparent 35% drop."

**Before:** "Average engagement rate rose from 54% to 61% this week (averaging the 7 daily percentages)."

**After:** "Recomputed from weekly totals (`engagedSessions / sessions`), period engagement rate moved from 55.1% (6,612 / 12,000) to 58.4% (7,125 / 12,200), a **+3.3 pp** gain."
