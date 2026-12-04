# Lesson Loop (Permanent Error Prevention)

Fixing an incident once is maintenance. Updating the system so the same class of mistake cannot happen again is engineering.

## Trigger Conditions
Run the lesson loop immediately after:
- A QA `NO-GO` verdict
- A production regression or failed deployment
- A recurring tooling or environment failure
- A human correction on style, architecture, or scope

## 4-Step Loop

1. **Root Cause (1–2 sentences):** State *why* the failure happened, not just what broke.
2. **Prevention Rule:** Write a concrete, testable rule that would have caught it earlier.
3. **Persist to SSOT:** Append the rule to `lessons.md` under the appropriate category.
4. **Propagate:** If a specific skill or router doc was missing a guard, update that `SKILL.md` directly so future runs inherit the fix automatically.
