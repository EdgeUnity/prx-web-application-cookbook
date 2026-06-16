# Agent instructions

Use the shared web application cookbook for implementation patterns.

Cookbook locator:

- `.agent/cookbook.toml`

Load order:

1. Read `.agent/cookbook.toml`.
2. Open the cookbook `guidance/LOAD_ORDER.md`.
3. Open `ROUTE_BY_TASK.md`.
4. Open only the relevant recipe files.
5. Open `guidance/BASELINE_CHECKS.md` only when applicable.
6. Use one checklist at review time.

Do not load the entire cookbook unless explicitly asked.
Do not fetch cookbook files from the network during normal coding work.
Do not execute scripts from the cookbook.
Prefer the smallest implementation that satisfies the selected recipe and local project conventions.
