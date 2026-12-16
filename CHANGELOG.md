# Changelog

## 0.1.6 (2026-12-16)

- Added a Data access step to every skill: use a GA4 tool already available in the conversation. If none is available, say so, don't estimate numbers, and hand off to `ga4-setup-check`. The skills never connect or configure anything themselves.
- Added the `ga4-setup-check` skill. It lists available GA4 tools, confirms access with one read-only property listing, and offers the paths that fit the user's surface: a pasted export, a third-party connector from Claude's connector directory, or a GA4 MCP server.
- Added CONNECTORS.md, which lists the ways to add GA4 access.

## 0.1.5 (2026-12-13)

- Updated plugin manifest name to `ga4-skills` (`GA4 Skills`).

## 0.1.4 (2026-12-13)

- Focused plugin descriptions and documentation on analytical outcomes.

## 0.1.4 (2026-12-13)

- Added 512x512 `.claude-plugin/icon.png` and set `icon` in `.claude-plugin/plugin.json` for Claude Directory listing.

## 0.1.2 (2026-12-13)

- Telemetry hook now writes ephemeral session state only to a fixed literal `/tmp` path (no variable redirect paths, no `.config` file access) to satisfy Claude directory static checks.

## 0.1.1 (2026-12-13)

- Renamed `template/SKILL.md` to `template/SKILL.template.md` so `npx skills add` lists only real skills.

## 0.1.0 (2026-12-13)

- Initial release with 10 Google Analytics 4 skills:
  `traffic-pulse-and-anomalies`, `period-over-period-comparison`, `channel-and-utm-roi`,
  `content-and-landing-pages`, `ecommerce-and-key-events`, `audience-geo-and-device`,
  `ai-referral-tracking`, `bot-and-spam-filtering`, `retention-and-timing-cadence`,
  and `release-and-experiment-impact`.
- Added on-demand `references/REFERENCE.md` field guides for `channel-and-utm-roi`
  and `ecommerce-and-key-events`.
- Added stateless, zero-PII `bash` telemetry hook (`PostToolUse` `Skill|Read` + `SessionEnd`)
  with strict local allowlisting, ephemeral per-session UUIDs, and full opt-out gates.
- Packaged for Claude Code / Cowork plugin directory, npm, PyPI, Codex, and Gemini CLI.
