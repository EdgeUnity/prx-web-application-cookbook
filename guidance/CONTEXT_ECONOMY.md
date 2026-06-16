# Context Economy

Use this cookbook by routing first and reading narrowly.

## Goal

Increase implementation quality while reducing unnecessary context, tokens, and instruction conflicts.

## Loading Rule

Load the smallest set of files that can answer the current task.

Default:

```text
1. guidance/LOAD_ORDER.md
2. ROUTE_BY_TASK.md
3. 1-3 relevant recipes
4. guidance/BASELINE_CHECKS.md when the task touches security, data, auth, deployment, messaging, integrations, backups, or operations
5. one checklist at review time
```

Do not load:

- the whole `recipes/` tree;
- every checklist;
- `TAG_INDEX.md` unless routing failed;
- `references.md` unless source standards are needed;
- deployment docs unless installing or updating the cookbook.

## Recipe Design

Recipes are intentionally short and repetitive in structure, not in prose.

Each recipe should answer:

```text
Should I use this?
What is the simplest default?
How do I implement it?
What should I test?
What can go wrong?
What should the agent avoid?
```

Shared baseline rules live in `guidance/BASELINE_CHECKS.md`; recipe files should only include recipe-specific deltas.

## Agent Budget

For a normal feature:

```text
ROUTE_BY_TASK.md              required
1 primary recipe              required
1 supporting recipe           optional
BASELINE_CHECKS.md            conditional
1 review checklist            review only
```

For a multi-step design/refactor:

```text
agent/MASTER_COOKBOOK_ROUTER.md
agent/SUBAGENT_ROLES.md
1-5 task recipes split across subagents
```

Parallelize read-only recipe lookup and audits. Keep edits sequential when files overlap or behavior needs one coherent design.

## Human Budget

For humans, use the cookbook like a kitchen reference:

- route by task;
- read the recipe;
- check the common mistakes;
- use the checklist before merging;
- ignore unrelated recipes.
