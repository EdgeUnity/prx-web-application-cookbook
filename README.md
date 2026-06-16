# Web Application Development Cookbook

A practical cookbook of web application recipes for humans and coding agents.

Use it when you want a boring, secure, maintainable answer to questions like:

- How should this login flow work?
- Which async messaging pattern fits this job?
- How do we make this webhook idempotent?
- What do we need before calling this backup strategy real?
- Is this singleton useful, or did we just create hidden global state?

The cookbook is not meant to make every app fancy. It is meant to make good defaults easy to find and bad complexity harder to introduce.

## The Cooking Metaphor

Good web application development is a lot like cooking.

A recipe is not the art. The art is knowing **which recipe fits the occasion**, which ingredients are already in the kitchen, and when a simpler dish is better than a showpiece.

This cookbook is built around that idea:

- use the right recipe for the current task;
- do the prep work before adding complexity;
- avoid turning every sandwich into a tasting menu;
- substitute carefully when your stack already has a strong local pattern;
- keep the kitchen clean enough that the next person can cook.

The cookbook only works if a human or AI agent can find the right recipe quickly. That is why the repo is organized around routing first and detailed reading second.

## When to Use This Cookbook

Use it when:

- starting a new web feature;
- reviewing agent-generated code;
- choosing between standard implementation patterns;
- adding auth, authorization, messaging, secrets, backups, integrations, or file handling;
- trying to avoid over-engineering;
- onboarding a coding agent to your project’s expected defaults;
- preparing a small, reviewable refactor.

Do not use it as a substitute for:

- your production incident runbook;
- your company-specific compliance requirements;
- a threat model for a high-risk system;
- local project conventions that are already simpler and safer;
- judgment.

## Core Rule

> Prefer the smallest behavior-preserving implementation that is secure, observable, and easy to understand.

## How to Find the Right Recipe

Start here:

1. [`START_HERE.md`](START_HERE.md) — the shortest human entry point.
2. [`ROUTE_BY_TASK.md`](ROUTE_BY_TASK.md) — maps common tasks to recipes.
3. One to three recipe files from [`recipes/`](recipes/).
4. [`guidance/BASELINE_CHECKS.md`](guidance/BASELINE_CHECKS.md) — shared security, testing, and operations checks.
5. A checklist from [`checklists/`](checklists/) only when reviewing.

Use these only when needed:

- [`INDEX.md`](INDEX.md) — full recipe list.
- [`TAG_INDEX.md`](TAG_INDEX.md) — keyword search fallback.
- [`indexes/SECURITY_CRITICAL.md`](indexes/SECURITY_CRITICAL.md) — high-risk security-sensitive recipes.
- [`indexes/OVERENGINEERING_RISK.md`](indexes/OVERENGINEERING_RISK.md) — recipes where agents often overbuild.
- [`agent/MASTER_COOKBOOK_ROUTER.md`](agent/MASTER_COOKBOOK_ROUTER.md) — multi-step or multi-agent work.

## Context and Token Efficiency

This repo is organized to minimize context waste.

Most agent mistakes happen when the agent loads too much, treats every guideline as equally relevant, or combines unrelated patterns. The cookbook avoids that by splitting content into small layers:

```text
small router files       find the right recipe
short recipes            solve one class of problem
shared baseline checks   avoid repeating common security/testing/ops text
agent rules              constrain agent behavior without bloating every recipe
indexes                  help search without loading recipe bodies
```

The intended loading pattern is:

```text
LOAD_ORDER.md
ROUTE_BY_TASK.md
1-3 relevant recipes
BASELINE_CHECKS.md when needed
one review checklist only at review time
```

Agents should **not** load the whole cookbook. Humans usually should not either.

Each recipe is written to be small and predictable:

```text
Problem
Do Not Use When
Simple Default Pattern
Implementation Steps
Implementation Sketch
Security Checklist
Testing Checklist
Operational Checklist
Common Mistakes
Agent Instructions
References
```

Recipe checklists contain recipe-specific deltas. The shared baseline lives in one place: [`guidance/BASELINE_CHECKS.md`](guidance/BASELINE_CHECKS.md).

## Main Files

```text
START_HERE.md                         Human starting point
ROUTE_BY_TASK.md                      Fast task-to-recipe routing
INDEX.md                              Full recipe index
TAG_INDEX.md                          Keyword fallback index
MANIFEST.md                           Package contents and version notes
VALIDATION.json                       Validation summary
references.md                         Source standards and references
DEPLOYMENT.md                         Deployment and update guidance
cookbook.json                         Machine-readable cookbook metadata

guidance/LOAD_ORDER.md               What agents should load first
guidance/BASELINE_CHECKS.md          Shared security/testing/ops baseline
guidance/CONTEXT_ECONOMY.md          How to keep context usage low

agent/COMMON_AGENT_RULES.md           Shared agent behavior rules
agent/MASTER_COOKBOOK_ROUTER.md       Multi-step routing and subagent dispatch
agent/SUBAGENT_ROLES.md               Relative subagent capability guidance
agent/USAGE_EXAMPLES.md               Example prompts and flows

recipes/                              Individual recipes grouped by topic
checklists/                           Human and agent review checklists
templates/                            Reusable templates and snippets
indexes/                              Security-critical and overengineering-risk indexes
```

## Cookbook Categories

```text
01 Architecture
02 Configuration
03 API Design
04 Data and Persistence
05 Messaging and Async Work
06 Identity and Authentication
07 Passwords and Secrets
08 Authorization and Sessions
09 Web Security
10 Backups and Disaster Recovery
11 Observability
12 Deployment and Release
13 Performance and Resilience
14 Integrations and Webhooks
15 Files and Media
16 Admin, Multi-Tenancy, and Privacy
17 Supply Chain
18 Testing
19 Frontend Web Patterns
20 Time, Locale, and Money
21 Pattern Catalog
```

## Agent Usage

For coding agents, use this instruction:

```text
Use this cookbook by routing first. Read the load order, find the task in ROUTE_BY_TASK.md, then load only the relevant recipe files. Do not load the whole cookbook. Prefer the simplest local implementation that satisfies the recipe. Do not introduce new architecture layers unless the selected recipe explicitly requires them.
```

Useful agent files:

- [`AGENTS.md`](AGENTS.md) — portable agent guidance.
- [`CLAUDE.md`](CLAUDE.md) — Claude-compatible bridge.
- [`agent/COMMON_AGENT_RULES.md`](agent/COMMON_AGENT_RULES.md) — concise shared rules.
- [`agent/MASTER_COOKBOOK_ROUTER.md`](agent/MASTER_COOKBOOK_ROUTER.md) — routing, subagent dispatch, and parallelization.

## Secure Deployment Model

Use GitHub as the **source of record**, not as the live mutable source that agents fetch during coding work.

Recommended flow:

```text
GitHub repo
  -> reviewed release artifact
  -> checksum recorded
  -> local read-only install or vendored snapshot
  -> one locator file in each application repo
  -> short AGENTS.md / CLAUDE.md pointing to the locator
```

Avoid this during normal implementation work:

```text
Agent, read https://raw.githubusercontent.com/org/web-application-cookbook/main/ROUTE_BY_TASK.md
```

Prefer this:

```text
download reviewed release
verify checksum
install locally
load from disk
```

See [`DEPLOYMENT.md`](DEPLOYMENT.md) for the full model.

## One-File Locator for Consumer Repos

Each application repo should contain one small file that tells agents where the cookbook lives.

Recommended path:

```text
.agent/cookbook.toml
```

Template:

```toml
[cookbook]
name = "web-application-cookbook"
version = "1.4.0"
base_dir = "~/agent-cookbooks/web-application-cookbook/current"
source_repo = "git@github.com:YOUR_ORG/web-application-cookbook.git"
source_ref = "v1.4.0"
source_commit = "<full commit sha>"
checksum_sha256 = "<release artifact sha256>"
allow_remote_fetch = false
allow_script_execution = false

[entrypoints]
start = "START_HERE.md"
route_by_task = "ROUTE_BY_TASK.md"
agent_router = "agent/MASTER_COOKBOOK_ROUTER.md"
common_agent_rules = "agent/COMMON_AGENT_RULES.md"
baseline_checks = "guidance/BASELINE_CHECKS.md"
load_order = "guidance/LOAD_ORDER.md"
context_economy = "guidance/CONTEXT_ECONOMY.md"

[loading]
default_policy = "route-first"
max_recipe_files_per_task = 3
max_checklist_files_per_task = 1
prefer_task_router = true
avoid_full_repo_load = true
```

Reusable copies are included in:

- [`templates/cookbook-locator.toml`](templates/cookbook-locator.toml)
- [`templates/consumer-AGENTS-snippet.md`](templates/consumer-AGENTS-snippet.md)

## Updating the Cookbook

Update the cookbook like code:

1. Change cookbook files in a dedicated branch.
2. Keep recipe changes small and task-scoped.
3. Validate links and required recipe sections.
4. Update [`MANIFEST.md`](MANIFEST.md).
5. Create a versioned release.
6. Publish a zip/tarball plus checksum.
7. Update consumer repos through a normal PR.
8. Keep cookbook updates separate from application feature changes.

## License

This package uses the [`PRX-Collect AI-Generated Free Use License`](LICENSE.md).

In plain English: everyone is free to use, copy, modify, distribute, sell, remix, and adapt this cookbook for public, private, commercial, or non-commercial use. Attribution is appreciated but not required. The material was mainly AI-generated and packaged for human and AI-agent use.
