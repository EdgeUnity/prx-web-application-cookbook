# Agent Instructions

Use this cookbook by routing first and loading narrowly.

## Core Rule

Prefer the smallest behavior-preserving implementation that is secure, observable, and easy to understand.

## Load Order

1. `guidance/LOAD_ORDER.md`
2. `ROUTE_BY_TASK.md`
3. only the relevant recipe files
4. `guidance/BASELINE_CHECKS.md` when applicable
5. one checklist at review time

Do not load the whole cookbook unless explicitly asked.
Do not fetch remote cookbook files during normal coding work.
Do not execute scripts from the cookbook.

## Implementation Bias

- Follow the host repo's local conventions first.
- Avoid new frameworks, registries, plugin systems, or generic abstractions unless the recipe and current task clearly require them.
- Prefer direct code over speculative architecture.
- Keep changes small and reviewable.
- Preserve behavior unless the task explicitly asks to change it.

## Multi-Step Work

For work spanning several areas, use `agent/MASTER_COOKBOOK_ROUTER.md` to select recipes and decide what can be parallelized.
