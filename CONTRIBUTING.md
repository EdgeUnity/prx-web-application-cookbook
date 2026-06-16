# Contributing

## Add a Recipe

1. Copy `templates/recipe-template.md`.
2. Put the new file under the closest `recipes/<topic>/` folder.
3. Keep the recipe practical and implementation-oriented.
4. Include `Do Not Use When`.
5. Include security, testing, operational, and agent sections.
6. Link to authoritative references when the recipe depends on a standard.

## Style

- Prefer direct language.
- Prefer the simplest safe default.
- Do not promote frameworks where a small pattern is enough.
- Include common mistakes.
- Include tests that catch the most likely failure.
- Mention idempotency, authorization, tenant isolation, secret handling, and observability when relevant.

## Review Standard

A good recipe helps a developer or agent make a smaller, safer, easier-to-review implementation.
