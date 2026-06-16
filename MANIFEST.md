# Manifest

Version: 1.4.0-github-ready
Generated/updated: 2026-06-15T23:48:40.735690+00:00

This repo-style cookbook contains:

- 83 recipe files
- 113 Markdown files
- 118 total files
- shared baseline checks in `guidance/BASELINE_CHECKS.md`
- fast routing in `ROUTE_BY_TASK.md`
- context-budget guidance in `guidance/CONTEXT_ECONOMY.md`
- recipe metadata for `security_critical` and `overengineering_risk`
- agent load-order guidance
- indexes for security-critical recipes and overengineering-risk recipes
- GitHub-ready root `README.md`
- deployment guidance in `DEPLOYMENT.md`
- cookbook locator template in `templates/cookbook-locator.toml`
- consumer repo agent snippet in `templates/consumer-AGENTS-snippet.md`
- custom license in `LICENSE.md`

## Notable v1.4.0 Changes

- Rewrote the README as a friendly GitHub entry point with the cookbook/cooking metaphor.
- Added explicit explanation of when and why to use a cookbook.
- Added `guidance/CONTEXT_ECONOMY.md`.
- Removed repeated baseline-check and common-agent-rule lines from recipes; common guidance now lives in shared files.
- Updated load-order guidance so agents read fewer files per task.
- Added the PRX-Collect AI-Generated Free Use License.
- Updated deployment guidance and locator template to use v1.4.0.

## Notable v1.3.1 Changes

- Added a GitHub-ready README with secure deployment guidance.
- Added explicit guidance to use GitHub as source of record, not as a live mutable runtime source for agents.
- Added recommended local install layouts for individual and team use.
- Added a one-file consumer repo locator pattern: `.agent/cookbook.toml`.
- Added a short `AGENTS.md` snippet for consumer repos.
- Added explicit agent restrictions against mutable remote loading and cookbook script execution.

## Notable v1.2 Changes

- Centralized repeated baseline checklist bullets.
- Replaced generic `Do Not Use When` boilerplate with category-specific guidance.
- Added missing `Implementation Sketch` sections.
- Added missing `References` sections.
- Fixed metadata so security-sensitive and overengineering-prone recipes are distinguishable.
- Added task routing and load-order guidance.
