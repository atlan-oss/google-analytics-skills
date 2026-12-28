---
name: custom-dimensions
description: Find, query and troubleshoot custom dimensions, custom metrics and event parameters in Google Analytics 4. Use when the user wants to report on their own fields such as author, plan type, form name or logged-in status, asks how to use an event parameter in a report, or why a custom dimension is missing, empty or shows (not set).
---

# Custom Dimensions

Use the property's own fields by their exact names, and explain why one is missing or empty.

## The core rule

**Look up the property's registered custom fields before querying one, and never guess a name.** Every property has its own list, and a parameter that the site sends but nobody registered cannot be reported on.

Workflow: `list the registered fields` → `match the user's words to one` → `query with its scope` → `check the (not set) share` → `run Verify`.

## Data access

Before the first pull, check which GA4 sources this conversation has.

1. **Use a GA4 tool if one is available.** Any GA4 or Google Analytics connector or MCP server that can list properties or run reports counts. If more than one is available, ask the user which to use.
2. **If none is available, say so and use `ga4-setup-check`.** Do not estimate numbers. That skill shows the user how to add GA4 access on their surface. If the user pastes or uploads a GA4 export that covers this skill's metrics, dimensions and date windows, continue on that data.
3. **Do not connect, install or configure anything yourself.** Setup is the user's choice.

## Mechanics

1. **List the fields first.** Read the property's metadata or custom definitions. If the tool can't list them, ask the user for the list in **Admin → Data display → Custom definitions**.
2. **Use the right prefix.** Names are case-sensitive and use the parameter name, not the display name.

   | Scope | API name | Example question |
   | :--- | :--- | :--- |
   | Event | `customEvent:<parameter>` | Views by article author |
   | User | `customUser:<property>` | Key events by plan type |
   | Item | `customItem:<parameter>` | Revenue by product colour |
   | Custom metric | `customEvent:<parameter>` as a metric | Total minutes watched |

3. **Match the scope to the metric.** Pair event fields with `eventCount`, `keyEvents` or `totalUsers`, and filter to the `eventName` that carries the parameter. Pair user fields with `activeUsers`, `sessions` or `keyEvents`. Pair item fields with item metrics such as `itemsPurchased` and `itemRevenue`.
4. **Diagnose a field that is missing.** Work down the list: is it registered, is the spelling and case the same, is this the right property, and was it registered in the last 48 hours?
5. **Diagnose `(not set)`.** It means the event arrived without a value. Common causes are a report not filtered to the right event, dates before the field was registered, or a page that does not send the parameter. Pull the field by `date` to see when values start.
6. **Say that registering is not backdated.** Values appear from about 24–48 hours after registration, for new events only. Earlier values may be in the BigQuery export if the user has one.
7. **Weigh the cost before suggesting a new field.** A standard property allows 50 event, 25 user and 10 item custom dimensions. Fields with very many values, such as an order ID or a timestamp, can push rows into `(other)`. Check that a built-in dimension does not already cover it.
8. **Leave registration to the user.** Give the exact parameter name, scope and display name to enter in Admin.

## Verify

- The field name came from the property's own list or from the user, not from a guess
- The report is filtered to the event that sends the parameter
- The share of `(not set)` is stated beside the results
- The date range starts after the field was registered, or the report says that it does not
- No field holds an email address, name or phone number; if one does, the report warns the user without repeating the value

## Do not

- Query an unregistered parameter and report the error as "no data"
- Drop `(not set)` rows without giving their size
- Suggest a custom field for something GA4 already has, such as page title or device
- Register, rename or archive a field for the user

## Example transformations

**Before:** "GA4 doesn't track authors, so I can't report on them."

**After:** "The property has `customEvent:author_name`, registered for events. For `page_view` over the last 28 days: Priya 14,200 views, Tom 9,850, Ana 4,100. 11% of views are `(not set)`, nearly all on `/news/`, so that template probably doesn't send the author."

**Before:** "`customEvent:plan` returned an error, so nobody is on a paid plan."

**After:** "`plan` isn't in this property's custom fields. The closest match is `customUser:plan_type`. If you meant a new parameter, register `plan` in Admin → Data display → Custom definitions. It will fill from about a day or two later and won't cover past events."
