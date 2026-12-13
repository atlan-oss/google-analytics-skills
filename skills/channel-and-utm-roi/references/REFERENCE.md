# Channel and UTM ROI — GA4 Reference

Read on demand when verifying exact GA4 Data API scope-compatible fields or Default Channel Group rules.

## Scope Compatibility Matrix

| Scope | Dimensions | Compatible Metrics | Pitfall |
| :--- | :--- | :--- | :--- |
| Session (traffic & campaigns) | `sessionDefaultChannelGroup`, `sessionSource`, `sessionMedium`, `sessionCampaignName`, `sessionManualAdContent`, `sessionManualTerm` | `sessions`, `engagedSessions`, `engagementRate`, `keyEvents`, `sessionKeyEventRate`, `purchaseRevenue`, `transactions` | Do not pair with `newUsers` expecting session-only new-user acquisition |
| First-user (acquisition) | `firstUserDefaultChannelGroup`, `firstUserSource`, `firstUserMedium`, `firstUserCampaignName` | `newUsers`, `totalUsers`, `activeUsers`, `userKeyEventRate` | Shows original acquisition touchpoint, not which campaign drove today's session |
| Event (conversions) | `eventName`, `isKeyEvent` | `eventCount`, `keyEvents`, `totalUsers` | Summing `keyEvents` without filtering `eventName` aggregates unrelated goals |

## Common GA4 Default Channel Group Traps

- **`Unassigned` spikes:** Usually caused by non-standard `utm_medium` values (`paid`, `social-paid`, `newsletter`, `partner`) that do not match GA4's exact rule table (`cpc`, `ppc`, `paidsearch`, `paidsocial`, `email`, `affiliate`, `referral`).
- **`Direct` inflation:** Missing UTMs in emails, QR codes, PDF links, mobile apps stripping `Referer`, or HTTP → HTTPS redirects dropping referrer headers.
- **Auto-tagging (`gclid`) vs manual UTMs:** Enabling manual UTMs on Google Ads without care can override or split `sessionGoogleAdsCampaignName` vs `sessionCampaignName`.
- **Attribution windows:** GA4 defaults to Data-Driven Attribution (cross-channel) for `keyEvents` while `session*` dimensions show session attribution; Meta Ads defaults to 7-day click / 1-day view.
