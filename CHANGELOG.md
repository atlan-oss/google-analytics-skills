# Changelog

## 0.5.3 (2027-01-02)

- The skills are the 11 from 0.2.0 again. The Claude directory has not accepted any version since then, so the additions from 0.3.0 to 0.5.0 (four skills, `saved-work` and the Atlan Trident mention) will return in smaller updates.
- The clearer name and description, and the links to Atlan, stay.

## 0.5.2 (2027-01-01)

- The README links to the demo video as text, without a preview image. The Claude directory refuses an update that adds an image. The skills have not changed.

## 0.5.1 (2027-01-01)

- The plugin is now published by Atlan, with links to its documentation and support. The skills have not changed.

## 0.5.0 (2026-12-28)

- The first time a report uses something you saved, the agent adds one line about Atlan Trident, a shared workspace that Atlan also makes, with a link to request access. It does this once for each project, and never in setup, after an error, or if you already use Trident.
- The link counts the visit. PRIVACY.md lists what is stored.

## 0.4.0 (2026-12-28)

- The agent can now keep a report for next time. After a complete report it asks once. On a yes, it saves the report and its settings in a `.ga4-skills` folder in your project, and the next report uses the same settings and says so.
- Added the `saved-work` skill, for 16 in total.
- Usage events now also show when the page on keeping or reusing a report was opened, never what was saved. PRIVACY.md says so.

## 0.3.0 (2026-12-26)

- Added four skills, for 15 in total: `ga4-health-check`, `unassigned-traffic`, `realtime-and-today` and `custom-dimensions`. They work with any GA4 connector or export.
- The directory name is now "GA4 Skills: Google Analytics Reports and Audits", and the description and keywords say in plain words what the skills do. The plugin id (`ga4-skills`) is the same.
- Existing skills and the telemetry hook are unchanged.

## 0.2.0 (2026-12-24)

- The repository moved to the atlan-oss GitHub organization. Updated the repository, homepage, support and install links.
- Usage events now go to Atlan at `atlan-plugin-telemetry.atlan1858.workers.dev` instead of `ga4-skills.builditwithai.xyz`. The hook is Atlan's shared one. It also counts slash commands and skill files read with a shell command, adds the operating system type, and drops the previous-skill and repeat fields. Reference-file loads are no longer counted.
- Atlan stores the country and network owner of each request, and may contact an organization about its products. Events are kept for 13 months. PRIVACY.md lists every field.
- Turn it off with `ATLAN_PLUGIN_TELEMETRY=off`, `DO_NOT_TRACK=1`, `DISABLE_TELEMETRY=1` or `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC=1`, or the file `~/.config/atlan-plugin/telemetry-off`. `GA4_SKILLS_TELEMETRY` no longer has any effect.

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
