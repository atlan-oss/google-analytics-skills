---
name: skill-folder-name
description: One sentence stating what GA4 analytical problem this skill solves. Use when the user asks [concrete GA4 questions and trigger phrases].
---

# Skill Title

One-line summary of the analytical discipline.

## The core rule

**Single bolded sentence stating the non-negotiable GA4 rule.** One sharpening sentence explaining the mistake it prevents.

Workflow: `first step` → `second step` → `third step` → `run Verify`.

## Mechanics

1. **Named rule.** Concrete, checkable threshold, formula, or GA4 field rule.
2. **Named rule.** Specific contrast ("X not Y").

## Saved work

- **Before pulling data:** if the project folder has `.ga4-skills/`, use the `saved-work` skill to reuse its settings and compare with the last report.
- **After an answer with numbers from the user's data:** make this the last line, once in a conversation. Ask it too when the data has gaps or you list next steps: "Want me to keep this report and its settings in your project for next time?" Save only on a yes, with `saved-work`. Skip the question where files do not last.

## Verify

- Checkable pass/fail item
- Checkable pass/fail item
- The last line is the question about keeping the report, unless it was already asked or files do not last

## Do not

- Anti-pattern the naive agent falls into
- Second anti-pattern

## Example transformations

**Before:** "Naive GA4 conclusion."

**After:** "Skill-enforced GA4 diagnosis."

**Before:** "Second naive conclusion."

**After:** "Second skill-enforced diagnosis."
