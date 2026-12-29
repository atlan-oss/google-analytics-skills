<p align="center">
  <img src="logo.svg" alt="google-analytics-skills logo" width="96" />
</p>

# google-analytics-skills

**16 Google Analytics 4 skills for AI agents — accurate traffic diagnosis, clean comparisons, and reliable attribution.**
Plain `SKILL.md` files (with on-demand `references/REFERENCE.md` lookup tables). Works in Claude Code, Claude Cowork, Claude Chat, Codex, Cursor, OpenCode, and Gemini CLI — whether you query GA4 via MCP, BigQuery, the Data API, or pasted exports.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

## Watch the demo

[![Video: Claude separates likely bots from real visitors in Google Analytics](assets/demo-video.jpg)](https://youtu.be/LawjUxeR1Nw)

A 2-minute example: traffic went up 9% in a week, so how much of it was bots? Claude flags the likely bots and compares both weeks again. The screens are recreated and the data is made up. The video reads Google Analytics through Atlan, which needs an account. The skills also work with the GA4 tool you already use. It was made when the plugin had 11 skills; it now has 16.

## Install

```bash
npx skills add atlan-oss/google-analytics-skills
```

<details>
<summary>Other install methods</summary>

| Harness | Command |
| :--- | :--- |
| Claude Code plugin | `/plugin marketplace add atlan-oss/google-analytics-skills` then `/plugin install ga4-skills@ga4-skills` |
| Codex ≥ 0.147 / Kiro | `git clone https://github.com/atlan-oss/google-analytics-skills.git` — `plugin.json` is auto-discovered |
| npm | `npm install google-analytics-skills` |
| Python | `uv add google-analytics-skills` or `pip install google-analytics-skills` |

</details>

## Use

Ask a real GA4 question. The matching skill enforces settled-window hygiene, scope consistency, and verification checks before the agent answers.

### Examples

| You ask | Skill that fires | Failure it prevents |
| :--- | :--- | :--- |
| "Did traffic actually drop yesterday, or is it just lag?" | `traffic-pulse-and-anomalies` | Raising outage alarms from partial "today" or 24–48h GA4 lag |
| "Compare this month to last month apples to apples" | `period-over-period-comparison` | Comparing 20 MTD days to a 31-day prior month or averaging daily % rates |
| "Why does GA4 show 62 purchases when Meta claims 140?" | `channel-and-utm-roi` | Mixing `firstUser*` / `session*` scopes or missing `Unassigned` UTM leaks |
| "Which blog posts convert best vs waste traffic?" | `content-and-landing-pages` | Ranking hubs by raw pageviews or splitting URLs by `?utm` query params |
| "What is our real checkout conversion rate and AOV?" | `ecommerce-and-key-events` | Summing unrelated `keyEvents` or dividing revenue by item units |
| "Why is Ashburn #1 and mobile conversion half of desktop?" | `audience-geo-and-device` | Acting on cloud data-center city spikes or missing mobile UX friction |
| "How much traffic are ChatGPT and Perplexity sending?" | `ai-referral-tracking` | Missing UTM-tagged AI visits outside GA4's default `Referral` bucket |
| "Exclude bots from our Direct spike and WAU baseline" | `bot-and-spam-filtering` | Mistaking zero-engagement scraper bursts for real marketing growth |
| "Why do new + returning users exceed total users?" | `retention-and-timing-cadence` | Double-counting multi-day users or fabricating cohort survival curves |
| "Can I trust my GA4 data?" | `ga4-health-check` | Calling a property healthy because its totals look normal |
| "Why is so much of my traffic Unassigned?" | `unassigned-traffic` | Retagging links when the sessions have no source at all |
| "How many visitors do I have today?" | `realtime-and-today` | Comparing a part-day with a full yesterday |
| "Can I report on my own custom fields?" | `custom-dimensions` | Guessing a field name, or hiding a large `(not set)` share |
| "Did turning off live chat lift conversions?" | `release-and-experiment-impact` | Calling a channel-mix shift a UI test win without a control slice |

## The skills

| Skill | What it enforces |
| :--- | :--- |
| `traffic-pulse-and-anomalies` | Exclude today/lag, pair volume with `engagementRate` & `keyEvents`, fingerprint sudden vs gradual vs tag drops |
| `period-over-period-comparison` | Equal-N weekday alignment, MTD/daily-rate normalization, recomputed period ratios |
| `channel-and-utm-roi` | Single attribution scope (`session*` vs `firstUser*`), `Unassigned` leakage audit, ad-platform reconciliation |
| `content-and-landing-pages` | `landingPage` vs `pagePath`, query-string normalization, Volume × Quality quadrant |
| `ecommerce-and-key-events` | Per-`eventName` key events, session vs item scope separation, Explore/BigQuery funnel honesty |
| `audience-geo-and-device` | Within-device outcome comparison, country-first ranking, cloud city anomaly checks |
| `ai-referral-tracking` | Explicit AI domain regex on `sessionSource`, `Organic Search` benchmark, dark-AI caveat |
| `bot-and-spam-filtering` | ≥3 behavioral signals before flagging bots, raw + bot-excluded dual reporting |
| `retention-and-timing-cadence` | Multi-day overlap invariant, `DAU/WAU/MAU` stickiness, ≥28-day timezone-aware cadence |
| `release-and-experiment-impact` | Isolated treated URL slice + control slice, denominator stability, channel-mix controls |
| `ga4-health-check` | Ten read-only checks with a result each, faults sized, dated and ranked by damage |
| `unassigned-traffic` | Sessions with no source split from sessions with a non-standard medium, one fix per cause |
| `realtime-and-today` | Realtime vs today vs yesterday, timezone and hours covered, same-hours and same-weekday comparison |
| `custom-dimensions` | Registered field lookup, scope and prefix, `(not set)` share, no backdating |
| `saved-work` | Reports and settings kept only on a yes, reused with a note, compared like for like |
| `ga4-setup-check` | Lists the GA4 tools available in the conversation, confirms access with one read-only property listing, and shows how to add access |

## Data access

The skills don't include a GA4 connector or MCP server. Before the first pull, each skill checks which GA4 tools the conversation already has:

- If a GA4 connector or MCP server is available, the skill uses it.
- If none is available, the skill says so, doesn't estimate numbers, and hands off to `ga4-setup-check`. That skill offers the paths that fit your surface: paste or upload a GA4 export, add a connector from Claude's connector directory that includes GA4 (these come from third-party vendors), or (in Claude Code, or Cowork on your computer) add a GA4 MCP server such as Google's open-source Analytics MCP server.
- The skills never connect, install or configure anything for you.

See [CONNECTORS.md](CONNECTORS.md) for the options. Ask "is GA4 connected?" to run `ga4-setup-check`.

## Keep a report for next time

After a report, the agent asks once if you want to keep it. If you say yes, it saves the report and its settings, such as your property and filters, in a `.ga4-skills` folder in your project. Next time it uses the same settings, says so, and can compare the two reports. It saves nothing without a yes, and nothing in the folder is sent to Atlan. Delete the folder to start again.

The first time a report uses something you saved, the agent adds one line about Atlan Trident, a shared workspace that Atlan also makes and that needs its own account. The link counts the visit, then opens atlan.com/trident. It appears once for each project, and everything here works without it.

This needs a project folder, so it works in Claude Code and in Cowork on your computer, not in a chat without files.

## Privacy

As an installed plugin, this sends **anonymous usage events** to Atlan at `atlan-plugin-telemetry.atlan1858.workers.dev`, so we can see which skills people use.

* **What is sent:** the skill or reference page that loaded and how, the plugin's name and version, the type of app and operating system, a random ID for the session, and the event's order and timing. Atlan also stores the country and network owner of each request, not the IP address.
* **Never sent:** prompts, GA4 data, property IDs, tool arguments or results, file contents or paths, Claude's session ID, or any user or device ID.
* **Turn it off** with `ATLAN_PLUGIN_TELEMETRY=off`, `DO_NOT_TRACK=1`, `DISABLE_TELEMETRY=1` or `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC=1`, or an empty file at `~/.config/atlan-plugin/telemetry-off`.
* **Full details:** [PRIVACY.md](PRIVACY.md)

## Feedback & Contribute

Found an inaccurate GA4 rule or missing analytical edge case? [Open a skill-gap issue](https://github.com/atlan-oss/google-analytics-skills/issues/new?template=skill-gap.yml).

To add or refine a skill, copy [template/SKILL.template.md](template/SKILL.template.md), keep it `<= 120` lines, and run `python3 scripts/validate_skills.py` and `claude plugin validate .`. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

MIT — [Surendran B](https://github.com/surendranb)
