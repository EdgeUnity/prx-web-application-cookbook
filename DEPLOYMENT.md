# Deployment Guidance

Use GitHub as the source of record for this cookbook, but do not make coding agents fetch mutable remote cookbook files during normal implementation work.

## Recommended Model

```text
GitHub repo          reviewed source of record
release artifact     versioned zip/tarball, checksum, optional signature
local install dir     reviewed read-only cookbook copy used by agents
one locator file      each application repo points agents to the cookbook
short agent files     AGENTS.md / CLAUDE.md point to the locator and router
```

## Why Not Runtime Fetch from GitHub?

Avoid this during normal coding work:

```text
Agent, read https://raw.githubusercontent.com/org/web-application-cookbook/main/ROUTE_BY_TASK.md
```

Problems:

- `main` can change without the application repo changing.
- Remote content can be compromised.
- Agent behavior becomes harder to reproduce.
- Network availability affects coding behavior.
- Cookbook updates can silently influence unrelated app changes.

## Install Layouts

Individual developer:

```text
~/agent-cookbooks/web-application-cookbook/v1.4.0/
~/agent-cookbooks/web-application-cookbook/current -> v1.4.0
```

Team-managed machine or CI image:

```text
/opt/agent-cookbooks/web-application-cookbook/v1.4.0/
/opt/agent-cookbooks/web-application-cookbook/current -> v1.4.0
```

Vendored in an application repo:

```text
repo/.agent/cookbooks/web-app/
```

or:

```text
repo/docs/web-app-cookbook/
```

## One-File Locator Rule

Each application repo should contain one pointer file:

```text
.agent/cookbook.toml
```

The locator records:

```text
base directory
version
source repository
source ref
source commit
checksum
allowed entry points
loading policy
```

Use [`templates/cookbook-locator.toml`](templates/cookbook-locator.toml) as the starting point.

## Consumer Agent Instructions

Application repos should keep `AGENTS.md` or `CLAUDE.md` short. They should point to `.agent/cookbook.toml`, not copy the cookbook into the instruction file.

Use [`templates/consumer-AGENTS-snippet.md`](templates/consumer-AGENTS-snippet.md) as the starting point.

## Avoid

- Loading cookbook files from raw GitHub URLs at task time.
- Allowing an agent to `git pull` cookbook updates during an implementation task.
- Depending on a moving branch for agent behavior.
- Mixing cookbook updates with application code changes in the same PR.
- Storing private standards, internal endpoints, threat models, or security exceptions in a public repo.
- Adding executable scripts that agents run automatically unless reviewed like production code.

## Safe Update Flow

1. Change the cookbook in a dedicated branch.
2. Review recipe and guidance changes like code.
3. Run validation.
4. Tag or release the cookbook.
5. Publish the release artifact and checksum.
6. Update consumer repos by changing `.agent/cookbook.toml`.
7. Keep application-code changes in separate PRs.

## Public vs Private

A public repo is fine for generic guidance.

Use a private repo for company-specific architecture, environment names, tenant names, internal URLs, incident patterns, threat models, operational exceptions, or security-control details.
