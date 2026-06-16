# Common Agent Rules

Apply these rules whenever an agent uses the cookbook.

- Inspect nearby code first and follow the local convention.
- Implement the smallest direct version that satisfies the current need.
- Do not introduce frameworks, registries, plugins, generic engines, or new dependencies unless the recipe and current requirement justify them.
- Preserve behavior unless the task explicitly asks for behavior change.
- Keep changes small and reviewable.
- After editing, review the diff and remove speculative abstraction.
- Report the recipe used, behavior changed/preserved, security checks, tests/checks run, and remaining risks.
