# Agent Prompt Template

Use this when asking a coding agent to implement a web app pattern.

```text
Use the web application cookbook.

Task:
<describe task>

Relevant recipes:
- <recipe path>
- <recipe path>

Constraints:
- Preserve existing behavior unless explicitly stated.
- Follow nearby project patterns.
- Do not introduce new dependencies/frameworks unless clearly required.
- Keep the change small and reviewable.
- Include security, testing, and operational checks from the recipe.

Before editing:
1. Inspect nearby code.
2. State which recipe(s) apply.
3. State the simplest implementation plan.

After editing:
1. Run relevant tests/checks.
2. Review the diff for overengineering.
3. Report behavior changed, behavior preserved, tests run, and remaining risks.
```
