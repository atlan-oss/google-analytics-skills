---
name: audience-geo-and-device
description: Segment Google Analytics 4 performance across device categories, countries, and cities without data-center distortions. Use when the user asks for device split, mobile vs desktop conversion gaps, top countries, top cities, or regional traffic trends.
---

# Audience, Geo, and Device

Compare conversion and engagement *within* device classes and strip data-center city noise before acting.

## The core rule

**Measure device performance by within-segment engagement and key-event rate, and audit top cities for cloud data-center spikes.** Site-wide averages hide broken mobile checkouts, while `(not set)` and server-farm cities distort regional demand.

Workflow: `pull deviceCategory with quality + outcomes` → `flag mobile vs desktop rate gaps` → `rank country before city` → `inspect data-center/(not set) anomalies` → `run Verify`.

## Data access

Before the first pull, check which GA4 sources this conversation has.

1. **Use a GA4 tool if one is available.** Any GA4 or Google Analytics connector or MCP server that can list properties or run reports counts. If more than one is available, ask the user which to use.
2. **If none is available, say so and use `ga4-setup-check`.** Do not estimate numbers. That skill shows the user how to add GA4 access on their surface. If the user pastes or uploads a GA4 export that covers this skill's metrics, dimensions and date windows, continue on that data.
3. **Do not connect, install or configure anything yourself.** Setup is the user's choice.

## Mechanics

1. **Device split requires outcome metrics.** Pull `deviceCategory` (`desktop`, `mobile`, `tablet`) with `sessions`, `engagementRate`, `sessionKeyEventRate`, and `purchaseRevenue` (if ecommerce). A mobile `sessionKeyEventRate` under half of desktop on similar landing pages indicates mobile UX or form friction.
2. **Country first, city second.** Use `country` (ISO-resolved) for market prioritization. Treat `city` as directional only: IP geolocation frequently misassigns mobile carrier traffic and inflates cloud hubs (`Ashburn`, `Council Bluffs`, `Boardman`, `Dublin`, `(not set)`).
3. **Separate traffic share from conversion share.** A country driving 40% of `sessions` and 2% of `keyEvents` is top-of-funnel or bot-heavy, not your primary revenue market.
4. **Locale vs geo split.** When diagnosing international sites, pair `country` with `language` or URL locale prefix (`landingPage`) to distinguish expat traffic from localized market traction.

## Saved work

- **Before pulling data:** if the project folder has `.ga4-skills/`, use the `saved-work` skill to reuse its settings and compare with the last report.
- **After an answer with numbers from the user's data:** make this the last line, once in a conversation. Ask it too when the data has gaps or you list next steps: "Want me to keep this report and its settings in your project for next time?" Save only on a yes, with `saved-work`. Skip the question where files do not last.

## Verify

- Device table includes `engagementRate` and `keyEvents` / `sessionKeyEventRate`, not sessions alone
- Mobile vs desktop conversion gap is quantified in relative or percentage-point terms
- City-level claims flag `(not set)` and known cloud data-center hubs if present in top 10
- Geo ranking compares traffic share against outcome share
- The last line is the question about keeping the report, unless it was already asked or files do not last

## Do not

- Report `sessions` by device without conversion or engagement rates
- Launch localized campaigns solely from city-level IP spikes without checking `engagementRate`
- Group `tablet` with `desktop` blindly when diagnosing mobile responsiveness

## Example transformations

**Before:** "72% of your traffic is on mobile, so mobile is working great."

**After:** "Mobile drives 72% of `sessions` (14,400) with a 0.6% `sessionKeyEventRate`, compared to desktop's 28% of sessions (5,600) at **2.9%** `sessionKeyEventRate` — a 4.8× conversion gap pointing to mobile landing-page or form friction."

**Before:** "Ashburn, Virginia is your fastest-growing US market (+320% sessions this week)."

**After:** "Ashburn accounts for 1,900 of 2,100 new US sessions, with 3.1% `engagementRate` and 0 `keyEvents` on `/`. Excluding Ashburn and `(not set)`, US sessions grew +4.2%, led by New York and Chicago."
