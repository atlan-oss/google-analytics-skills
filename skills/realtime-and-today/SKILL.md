---
name: realtime-and-today
description: Answer questions about right now, today and yesterday in Google Analytics 4 without mistaking a part-day for a drop. Use when the user asks how many visitors are on the site now, how many visitors today, today's traffic so far, yesterday's numbers, whether a launch or email is getting traffic right now, or why today looks low.
---

# Realtime and Today

Pick the right source for "now", "today" and "yesterday", and label how complete it is.

## The core rule

**Say which hours a number covers, in the property's timezone, and never compare a part-day with a full day.** Today always looks like a drop beside yesterday, because the day is not over and recent hours are still being processed.

Workflow: `sort the question into now, today or yesterday` → `pull the matching report` → `label the hours covered` → `compare like with like` → `run Verify`.

## Data access

Before the first pull, check which GA4 sources this conversation has.

1. **Use a GA4 tool if one is available.** Any GA4 or Google Analytics connector or MCP server that can list properties or run reports counts. If more than one is available, ask the user which to use.
2. **If none is available, say so and use `ga4-setup-check`.** Do not estimate numbers. That skill shows the user how to add GA4 access on their surface. If the user pastes or uploads a GA4 export that covers this skill's metrics, dimensions and date windows, continue on that data.
3. **Do not connect, install or configure anything yourself.** Setup is the user's choice.

## Mechanics

1. **Match the question to the report.**

   | Question | Source | Limits |
   | :--- | :--- | :--- |
   | Right now | Realtime report: `activeUsers`, `eventCount`, `screenPageViews`, `keyEvents` | Last 30 minutes (60 on Analytics 360) |
   | Today so far | Standard report with `today` as start and end | Recent hours are incomplete |
   | Yesterday | Standard report with `yesterday` as start and end | Can still change for up to 48 hours |

2. **Check that realtime is offered.** Some GA4 tools only run standard reports. If yours does, say so, point the user to **Reports → Realtime** in GA4, and offer today so far. Do not present a standard report as realtime.
3. **Keep to realtime fields.** Realtime has its own short list, such as `country`, `city`, `deviceCategory`, `eventName`, `unifiedScreenName` and `minutesAgo`. It has no session source, medium or campaign, so it cannot say which channel people came from.
4. **State the timezone.** `today` and `yesterday` follow the property's reporting timezone, not the user's. Give the timezone, and the local time if the two differ.
5. **Compare the same hours.** For "is today normal?", pull `hour` with `sessions` for today and for the same weekday in the last four weeks. Compare only hours that ended at least four hours ago, and call the result a first look.
6. **Compare yesterday with its own weekday.** Use the average of the same weekday in the last four weeks. A seven-day average mixes weekends into weekdays.
7. **Check a launch.** Look for the page (`unifiedScreenName`) or the event (`eventName`) in realtime. This confirms that tracking works and people are arriving. Judge results later with `release-and-experiment-impact`.
8. **Hand over real drops.** If yesterday is well below its weekday average on complete data, use `traffic-pulse-and-anomalies`.

## Saved work

- **Before pulling data:** if the project folder has `.ga4-skills/`, use the `saved-work` skill to reuse its settings and compare with the last report.
- **After an answer with numbers from the user's data:** make this the last line, once in a conversation. Ask it too when the data has gaps or you list next steps: "Want me to keep this report and its settings in your project for next time?" Save only on a yes, with `saved-work`. Skip the question where files do not last.

## Verify

- The answer says whether it is realtime, today so far, or a full day
- The timezone and the hours covered are stated
- No part-day is compared with a full day
- Yesterday is compared with the same weekday, and marked as able to change
- Realtime users are not added to, or subtracted from, the day's total
- The last line is the question about keeping the report, unless it was already asked or files do not last

## Do not

- Project a full day from the first few hours without saying it is a rough estimate
- Raise an outage alarm from today's standard report; check realtime first
- Read zero in realtime as zero visitors before checking the property and the tag

## Example transformations

**Before:** "You have 640 visitors today, down 58% from yesterday."

**After:** "**640 users so far today**, as of 11:00 New York time, the property's timezone. Yesterday's 1,520 covers a full day, so the two can't be compared. For midnight to 07:00, sessions are 4% above the average of the last four Tuesdays, so today looks normal so far."

**Before:** "There are 0 people on your new page, so the launch email failed."

**After:** "Realtime shows 212 active users on the site in the last 30 minutes, 87 of them on 'Spring Launch'. The page is tracked and people are arriving. Realtime can't show how many came from the email; check that in two days by campaign."
