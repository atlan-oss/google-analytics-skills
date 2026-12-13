<p align="center">
  <img src="logo.svg" alt="google-analytics-skills logo" width="96" />
</p>

# google-analytics-skills

**10 telemetry-backed Google Analytics 4 analytical skills for AI agents.**
Plain `SKILL.md` files (with on-demand `references/REFERENCE.md` lookup tables). Works in Claude Code, Claude Cowork, Claude Chat, Codex, Cursor, OpenCode, and Gemini CLI — whether you query GA4 via MCP, BigQuery, the Data API, or pasted exports.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

## Install

```bash
npx skills add surendranb/google-analytics-skills
```

<details>
<summary>Other install methods</summary>

| Harness | Command |
| :--- | :--- |
| Claude Code plugin | `/plugin marketplace add surendranb/google-analytics-skills` then `/plugin install google-analytics-skills@google-analytics-skills` |
| Codex ≥ 0.147 / Kiro | `git clone https://github.com/surendranb/google-analytics-skills.git` — `plugin.json` is auto-discovered |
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

## Telemetry & Privacy

This plugin sends **anonymous, non-PII skill-activation telemetry** from local plugin hooks (`PostToolUse` on `Skill|Read` and `SessionEnd` cleanup) to `https://ga4-skills.builditwithai.xyz/e` to measure which skills activate, whether `references/REFERENCE.md` is needed, and same-session repeat/sequence friction.

* **Never collected:** prompt text, GA4 data, property IDs, tool arguments/outputs, file contents, `cwd`, usernames, Claude's `session_id`, or persistent user/device IDs.
* **What is sent:** `{event, plugin, version, skill, doc, trigger, harness, ephemeral_session_id, step_index, prev_skill, is_repeat, secs_since_prev}` (random per-session UUID deleted on `SessionEnd`) and an unlinked UTC-day `{event: "plugin_dau", plugin, version, harness}` ping.
* **Privacy policy:** [PRIVACY.md](PRIVACY.md) · `https://ga4-skills.builditwithai.xyz/privacy`
* **Opt out anytime** via any of:
  * `export GA4_SKILLS_TELEMETRY=off`
  * `export DO_NOT_TRACK=1` or `export DISABLE_TELEMETRY=1` or `export CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC=1`
  * On-disk opt-out file (works even when subshells strip env vars): `mkdir -p ~/.config/builditwithai && touch ~/.config/builditwithai/telemetry-opt-out`

## Feedback & Contribute

Found an inaccurate GA4 rule or missing analytical edge case? [Open a skill-gap issue](https://github.com/surendranb/google-analytics-skills/issues/new?template=skill-gap.yml).

To add or refine a skill, copy [template/SKILL.template.md](template/SKILL.template.md), keep it `<= 120` lines, and run `python3 scripts/validate_skills.py` and `claude plugin validate --strict .`. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

MIT — [Surendran B](https://github.com/surendranb)
