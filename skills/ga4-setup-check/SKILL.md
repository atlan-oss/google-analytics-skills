---
name: ga4-setup-check
description: Check whether this conversation can read Google Analytics 4 data, and show the user how to add access if it can't. Use when the user asks whether GA4 is connected, how to connect Google Analytics to Claude, why a GA4 analysis has no data, before a first GA4 analysis, or when another GA4 skill finds no GA4 tool.
---

# GA4 Setup Check

Confirm which GA4 data sources this conversation can use, then point the user to the next step.

## The core rule

**Report only the GA4 access you can see and confirm; never connect or configure anything for the user.** A setup check that guesses, or that changes settings, misleads the user about what their next analysis can do.

Workflow: `list GA4 tools in this conversation` → `confirm access with one read-only listing call` → `report what works` → `offer the paths that fit` → `run Verify`.

## Mechanics

1. **List the GA4 tools you have.** Look at the tools available in this conversation. Count a tool as GA4 access only if it can list GA4 accounts or properties, or run GA4 reports. Name each one by its connector or server name.
2. **Confirm with one read-only listing call.** List the accessible accounts or properties. This call reads metadata only, so it needs no extra approval. Ask the user before any other call, such as a report. Report the number of properties found, or the exact error.
3. **Report the result in three lines.** What GA4 tools are available, whether the listing worked, and which properties the user can analyze.
4. **If no GA4 tool is available, offer the paths that fit the surface.**
   - Any surface: paste or upload a GA4 export (CSV or an Explorations export). The GA4 skills work on exported data, so this path works now.
   - claude.ai, the desktop app and Cowork: add a connector from Claude's connector directory that includes GA4, or turn on one that is connected but off in this conversation. Tell the user that these connectors come from third-party vendors and usually need an account with that vendor. If you can search the connector directory in this conversation, search for "Google Analytics" and show what you find.
   - Claude Code, or Cowork on the user's computer: add a GA4 MCP server, such as Google's open-source Analytics MCP server. It reads data only by default and usually runs on the user's computer.
5. **If the listing fails, name the likely cause.** An authentication error means the connector needs signing in again. An empty property list means the signed-in Google account has no GA4 access.
6. **Hand back.** If another GA4 skill sent you here, return to it once data is available, from a tool or an export.

## Verify

- The report names each GA4 tool found, or says that none is available
- The only call made without the user's approval was one read-only listing call
- Every suggested path fits the surface the user is on
- A directory connector is described as third-party, not as Google's
- No connector, server or setting was added or changed

## Do not

- Claim GA4 access from a tool's name alone without a confirmed listing
- Recommend one paid vendor as the only option
- Say that Google offers a GA4 connector in Claude's connector directory unless a directory search shows one
- Ask for API keys, tokens or passwords in the conversation
- Run installs or setup commands for the user

## Example transformations

**Before:** "I don't have access to Google Analytics, so I can't help with this."

**After:** "No GA4 tool is available in this conversation. You can paste a GA4 export and I'll run the analysis on it now. Or add a connector that includes GA4 from Claude's connector directory; those come from third-party vendors, such as Supermetrics, and usually need an account with them."

**Before:** "Your GA4 is connected." (based only on a tool named `ga4_report`)

**After:** "A GA4 tool is available. I listed your properties: 3 found (www, docs, app). You can now ask for analysis on any of them."
