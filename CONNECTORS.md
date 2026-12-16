# Connectors

GA4 Skills does not include a connector or MCP server. Each skill uses whatever GA4 tool the conversation already has. If there is none, the skill hands off to `ga4-setup-check`, which shows the user how to add access.

## What counts as a GA4 tool

Any connector or MCP server that can list GA4 accounts or properties, or run GA4 reports. The skills do not depend on a specific product or tool name.

## Ways to add GA4 access

| Path | Where it works | What to know |
|------|----------------|--------------|
| Paste or upload a GA4 export (CSV or Explorations export) | Every surface | Works now, with no setup. |
| A connector from Claude's connector directory that includes GA4 | claude.ai, the desktop app, Cowork | These come from third-party vendors, such as Supermetrics and Windsor.ai, and usually need an account with that vendor. As of December 2026, Google has no GA4 connector in the directory. |
| A GA4 MCP server, such as Google's open-source [Analytics MCP server](https://github.com/googleanalytics/google-analytics-mcp) | Claude Code, Cowork on your computer | Usually runs on your computer; it can also be hosted. Reads data only by default (write tools need the `--allow-write` flag). Needs Google Cloud credentials with the Analytics read-only scope for your GA4 property. |

Vendor names are examples, not recommendations. Check the connector directory for the current list.
