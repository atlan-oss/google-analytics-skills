---
name: unassigned-traffic
description: Find the cause of Unassigned and (not set) traffic in Google Analytics 4 and name the fix for each group of sessions. Use when the user asks why traffic is Unassigned, what (not set) means in source, medium or landing page, how to fix Unassigned, why a campaign is missing from its channel, or why Unassigned suddenly grew.
---

# Unassigned Traffic

Split Unassigned into its causes, because each cause has a different fix.

## The core rule

**Separate sessions with no source from sessions whose source fits no channel rule before suggesting a fix.** The first is a tagging or collection problem; the second is a link-naming problem, and fixing one does nothing for the other.

Workflow: `size it` → `split by source and medium` → `match each row to a cause` → `find the start date` → `run Verify`.

## Data access

Before the first pull, check which GA4 sources this conversation has.

1. **Use a GA4 tool if one is available.** Any GA4 or Google Analytics connector or MCP server that can list properties or run reports counts. If more than one is available, ask the user which to use.
2. **If none is available, say so and use `ga4-setup-check`.** Do not estimate numbers. That skill shows the user how to add GA4 access on their surface. If the user pastes or uploads a GA4 export that covers this skill's metrics, dimensions and date windows, continue on that data.
3. **Do not connect, install or configure anything yourself.** Setup is the user's choice.

## Mechanics

1. **Leave out the newest days.** Channel data for the last 24–48 hours is still being processed and often shows as Unassigned. End the window at `2daysAgo`.
2. **Size it.** Pull `sessionDefaultChannelGroup` with `sessions`, `engagedSessions` and `keyEvents` for 28 days. Under 5% of sessions and 10% of key events is common; say so and stop unless the user wants the detail.
3. **Split it.** Filter to `Unassigned` and pull `sessionSource`, `sessionMedium` and `sessionCampaignName` with `sessions`. Match each row:

   | Row looks like | Cause | Fix |
   | :--- | :--- | :--- |
   | Source and medium both `(not set)` | The session has no `session_start`: an event fired before the Google tag, a consent change, or a server-side event sent without a session ID | Load the Google tag first; send `session_id` with server-side events; review consent mode |
   | Real source, medium such as `newsletter`, `social-paid`, `partner` | The medium matches no channel rule | Change the link to a standard medium |
   | Real source, medium `(not set)` | `utm_source` without `utm_medium` | Add `utm_medium` to the link |
   | Landing page `(not set)` | The session has events but no `page_view` | Send `page_view` first, or report these sessions apart |

4. **Use standard mediums.** `email`; `cpc` or `ppc` for paid search and paid social; `social`; `affiliate`; `referral`; `display`, `banner` or `cpm`; `sms`. A medium ending in `push` counts as Mobile Push Notifications. For paid mediums, GA4 also checks the source, so `cpc` from an unknown site becomes Paid Other.
5. **Read the raw link values.** If the tool offers them, pull `sessionManualSource`, `sessionManualMedium` and `sessionManualCampaignName`. They show what was typed in the link.
6. **Find the start.** Pull Unassigned `sessions` by `date` for 90 days. A step on one date points to a release, a consent banner or a new campaign. A steady level points to habit in link naming.
7. **Explain what changes.** Fixes apply to new sessions only. For past reports, show the channel each group belongs to and restate the totals beside the originals. For efficiency of campaigns overall, use `channel-and-utm-roi`.

## Saved work

- **Before pulling data:** if the project folder has `.ga4-skills/`, use the `saved-work` skill to reuse its settings and compare with the last report.
- **After an answer with numbers from the user's data:** make this the last line, once in a conversation. Ask it too when the data has gaps or you list next steps: "Want me to keep this report and its settings in your project for next time?" Save only on a yes, with `saved-work`. Skip the question where files do not last.

## Verify

- The window ends at least two days ago
- The report gives Unassigned as a share of sessions and of key events
- `(not set)` rows and rows with a real source are sized separately
- Every non-standard medium is listed with its sessions and the value to use
- Restated channel totals sit beside the original GA4 totals
- The last line is the question about keeping the report, unless it was already asked or files do not last

## Do not

- Treat Unassigned as Direct; Direct has no referrer or campaign, while Unassigned matched no rule
- Tell the user to retag links when most rows are `(not set)`
- Promise that a fix will correct past sessions
- Change tags, links or channel settings for the user

## Example transformations

**Before:** "18% of your traffic is Unassigned. Check your UTM tags."

**After:** "Unassigned is 18% of sessions (5,400). **4,100 have no source at all** and began on Oct 14, the day the new consent banner went live, so links are not the cause. The other 1,300 come from `utm_medium=newsletter`; change it to `email` and they will count as Email."

**Before:** "Unassigned jumped to 35% yesterday, so tracking broke."

**After:** "Yesterday is still being processed. For the 28 days ending two days ago, Unassigned is steady at 3.1%, with no step on any date. Check yesterday again in two days."
