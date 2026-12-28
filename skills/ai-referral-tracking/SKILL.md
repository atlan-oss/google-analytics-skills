---
name: ai-referral-tracking
description: Measure and compare traffic arriving from AI assistants (ChatGPT, Claude, Perplexity, Gemini, Copilot) in Google Analytics 4. Use when the user asks about AI referral traffic, LLM discovery, ChatGPT vs Google Search traffic, or AI assistant sources.
---

# AI Referral Tracking

Explicitly match AI assistant domains on `sessionSource` and benchmark their quality against Organic Search.

## The core rule

**Never rely on GA4's default `Referral` channel alone to count AI traffic.** Match known AI assistant hostnames on `sessionSource` (and `pageReferrer` when stripped), separate UTM-tagged visits (`utm_source=chatgpt.com`), and compare conversion quality against `Organic Search`.

Workflow: `filter sessionSource with AI domain regex` → `bucket by assistant family` → `compare quality vs Organic Search` → `track week-over-week share` → `run Verify`.

## Data access

Before the first pull, check which GA4 sources this conversation has.

1. **Use a GA4 tool if one is available.** Any GA4 or Google Analytics connector or MCP server that can list properties or run reports counts. If more than one is available, ask the user which to use.
2. **If none is available, say so and use `ga4-setup-check`.** Do not estimate numbers. That skill shows the user how to add GA4 access on their surface. If the user pastes or uploads a GA4 export that covers this skill's metrics, dimensions and date windows, continue on that data.
3. **Do not connect, install or configure anything yourself.** Setup is the user's choice.

## Mechanics

1. **Explicit AI domain regex on `sessionSource`.** Match case-insensitively against:
   `chatgpt\.com|chat\.openai\.com|claude\.ai|perplexity\.ai|gemini\.google\.com|copilot\.microsoft\.com|grok\.com|you\.com|phind\.com|poe\.com|meta\.ai`
2. **Collapse subdomains and UTM aliases.** Combine `chatgpt.com` and `chat.openai.com` into `ChatGPT`, and `l.perplexity.ai` / `perplexity.ai` into `Perplexity`, so split hostnames do not fragment rankings.
3. **Always pair with `Organic Search` benchmark.** Report AI referrals as (a) absolute `sessions`, (b) `% of total sessions` and `% of organic+AI discovery`, and (c) `engagementRate` + `sessionKeyEventRate` side by side with `Organic Search`.
4. **Expose the dark-AI caveat.** Native mobile apps (ChatGPT iOS/Android, Claude mobile, Gemini app) and Perplexity desktop frequently strip `Referer` headers and land in `Direct`. State clearly that GA4 captures *browser-referred* AI sessions only.

## Saved work

- **Before pulling data:** if the project folder has `.ga4-skills/`, use the `saved-work` skill to reuse its settings and compare with the last report.
- **After an answer with numbers from the user's data:** make this the last line, once in a conversation. Ask it too when the data has gaps or you list next steps: "Want me to keep this report and its settings in your project for next time?" Save only on a yes, with `saved-work`. Skip the question where files do not last.

## Verify

- AI traffic is filtered on `sessionSource` across all major assistant domains, not just `chatgpt.com`
- Subdomains/aliases for the same assistant are merged in summary totals
- AI engagement and key-event rates are compared against `Organic Search`
- Stripped mobile-app referrer leakage into `Direct` is explicitly noted
- The last line is the question about keeping the report, unless it was already asked or files do not last

## Do not

- Treat `Direct` traffic spikes as AI referrals without landing-page or referrer evidence
- Conclude AI traffic is zero if `sessionDefaultChannelGroup = 'Referral'` omits `utm_source=chatgpt.com`
- Compare AI referral growth week-over-week using raw counts without settled-day alignment

## Example transformations

**Before:** "ChatGPT sent 42 sessions this month. AI traffic is negligible."

**After:** "Browser-referred AI sessions totaled **186** (`ChatGPT` 112, `Perplexity` 48, `Claude` 19, `Gemini` 7) — 2.4% of discovery traffic, up +34% vs prior 28 days. Notably, AI visitors convert at **3.8%** `sessionKeyEventRate` vs 1.9% for `Organic Search`. App-based AI clicks with stripped referrers land in `Direct` and are excluded."

**Before:** "Google Search sent 5,000 sessions and AI sent 150, so AI doesn't matter for our pricing page."

**After:** "On `/pricing`, AI referrals delivered 44 of 390 non-brand entries (11.3%) and 7 `demo_request` key events (15.9% rate) — concentrating heavily on commercial comparison pages even though site-wide volume is 3%."
