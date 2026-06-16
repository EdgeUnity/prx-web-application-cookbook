# Load Order

Use this order so humans and agents do not load the whole cookbook unnecessarily.

## Normal Task

1. `ROUTE_BY_TASK.md`
2. One primary recipe from `recipes/`
3. One or two supporting recipes only if the task crosses boundaries
4. `guidance/BASELINE_CHECKS.md` when the task touches security, data, auth, deployment, messaging, integrations, backups, or operations
5. One checklist from `checklists/` at review time

## Agent Task

1. `guidance/LOAD_ORDER.md`
2. `ROUTE_BY_TASK.md`
3. `agent/COMMON_AGENT_RULES.md`
4. Relevant recipe files only
5. `guidance/BASELINE_CHECKS.md` only when applicable
6. `agent/MASTER_COOKBOOK_ROUTER.md` only for multi-step or multi-subagent work

## Usually Do Not Load

- `TAG_INDEX.md` unless keyword routing is needed
- `INDEX.md` unless browsing the full catalog
- `references.md` unless checking source standards
- `DEPLOYMENT.md` unless installing or updating the cookbook
- the entire `recipes/` directory

See `guidance/CONTEXT_ECONOMY.md` for the rationale.
