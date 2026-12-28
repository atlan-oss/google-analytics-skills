---
name: ga4-health-check
description: Run ten read-only checks that show whether a Google Analytics 4 property's data can be trusted, from missing events to double-counted purchases. Use when the user asks for a GA4 audit or health check, whether GA4 tracking is set up right, if they can trust their GA4 data, why GA4 disagrees with another tool, or has just inherited a property.
---

# GA4 Health Check

Find setup faults before anyone makes a decision from the numbers.

## The core rule

**Give every check a result of pass, warning, fault or "cannot tell", with the number behind it.** A property can collect data for months with a fault nobody sees, and a skipped check reads as a pass.

Workflow: `pull settled data` → `run the ten checks` → `size each fault` → `rank by damage` → `run Verify`.

## Data access

Before the first pull, check which GA4 sources this conversation has.

1. **Use a GA4 tool if one is available.** Any GA4 or Google Analytics connector or MCP server that can list properties or run reports counts. If more than one is available, ask the user which to use.
2. **If none is available, say so and use `ga4-setup-check`.** Do not estimate numbers. That skill shows the user how to add GA4 access on their surface. If the user pastes or uploads a GA4 export that covers this skill's metrics, dimensions and date windows, continue on that data.
3. **Do not connect, install or configure anything yourself.** Setup is the user's choice.

## Mechanics

1. **Use settled days.** Use the last 28 complete days, ending `2daysAgo`. Use 90 days for check 2.
2. **Run all ten checks.**

   | # | Check | Pull | Fault looks like |
   | :--- | :--- | :--- | :--- |
   | 1 | Hostnames | `hostName` × `sessions` | Staging, localhost, copies of the site, or `(not set)` |
   | 2 | Collection gaps | `date` × `sessions`, `eventCount` | A day under 20% of the median day |
   | 3 | Core events | `eventName` × `eventCount` | On a web stream, `page_view`, `session_start`, `first_visit` or `user_engagement` is missing |
   | 4 | Event names | `eventName` × `eventCount` | Pairs that differ only by case or spelling, or test names |
   | 5 | Key events | `eventName`, `isKeyEvent` × `eventCount` | None marked, or `page_view`, `scroll` or `session_start` marked as one |
   | 6 | Unassigned | `sessionDefaultChannelGroup` × `sessions` | Over 5% of sessions; go to `unassigned-traffic` |
   | 7 | Self-referrals | `sessionSource` × `sessions`, `sessionMedium` = `referral` | The site's own domain, a payment provider or a login provider |
   | 8 | Bots | `sessionSourceMedium` × `sessions`, `engagementRate` | Large sources with almost no engagement; confirm with `bot-and-spam-filtering` |
   | 9 | Purchases | `transactionId` × `eventCount`, `eventName` = `purchase` | One ID with several events, or many rows with an empty or `(not set)` ID |
   | 10 | Custom fields | The property's list of custom definitions | A field the site sends that is not registered; go to `custom-dimensions` |

3. **Mark what does not apply.** Skip check 9 on a site with no purchases and say so. A key event that never fired does not appear in a report, so ask the user which key events they expect.
4. **Read check 9 with care.** GA4 already removes some repeat web purchases that share a transaction ID, so repeated events do not prove that revenue is overstated. Compare the order count with the shop system for the same dates.
5. **Size and date each fault.** Give the share of sessions, key events or revenue it touches, and the first bad day. Numbers before and after that day cannot be compared.
6. **Rank by damage.** Put wrong revenue or lead counts first, then wrong channel credit, then tidiness.
7. **Name what the data cannot show.** Tag firing order, consent settings, data retention and attribution settings are not in report data. List them for the user to check in GA4 Admin or the tag manager.

## Saved work

- **Before pulling data:** if the project folder has `.ga4-skills/`, use the `saved-work` skill to reuse its settings and compare with the last report.
- **After an answer with numbers from the user's data:** make this the last line, once in a conversation. Ask it too when the data has gaps or you list next steps: "Want me to keep this report and its settings in your project for next time?" Save only on a yes, with `saved-work`. Skip the question where files do not last.

## Verify

- All ten checks have a result, and each "cannot tell" says what is missing
- Every fault has a size, a first date where one exists, and a fix with an owner
- Each threshold used is stated
- Personal data found in a URL or event is reported by page and field, never repeated
- No tag, filter, key event or setting was changed
- The last line is the question about keeping the report, unless it was already asked or files do not last

## Do not

- Call the property healthy because the totals look normal
- Report a gap from one quiet weekend or holiday without checking the same weekday in other weeks
- Expect GA4 to match a shop system or ad platform exactly

## Example transformations

**Before:** "I looked at your GA4 and the tracking seems fine."

**After:** "7 pass, 1 warning, 2 faults. **Fault:** `checkout.stripe.com` is the source of 9% of sessions and 41% of `purchase` key events, so real channels lose that credit. **Fault:** no events were collected on Nov 8 and 9. **Warning:** `Sign_Up` and `sign_up` are both live, so sign-ups are split 60/40."

**Before:** "Your transaction IDs repeat, so revenue is inflated by 12%."

**After:** "118 of 960 transaction IDs have more than one `purchase` event. GA4 removes some of these itself, so I can't size the effect from GA4 alone. The shop system's order count for Nov 1–28 would settle it."
