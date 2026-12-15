<div align="center">

<!-- PNG rather than SVG: GitHub proxies README images through camo, which
     handles SVG unreliably. The sources are in branding/src/. -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/commit-check/.github/main/branding/banner-dark.png">
  <img src="https://raw.githubusercontent.com/commit-check/.github/main/branding/banner-light.png" alt="Commit Check">
</picture>

**Commit policy as code for teams and AI agents.**

Catch bad commits, human or AI — one config file, from your commit hook to every pull request.

[![PyPI](https://img.shields.io/pypi/v/commit-check?labelColor=0b1620&logo=pypi&logoColor=white&color=2c9ccd)](https://pypi.org/project/commit-check/)
[![Downloads](https://img.shields.io/pepy/dt/commit-check?labelColor=0b1620&color=2c9ccd)](https://pepy.tech/projects/commit-check)
[![Marketplace](https://img.shields.io/badge/Marketplace-commit--check--action-2c9ccd?labelColor=0b1620&logo=githubactions&logoColor=white)](https://github.com/marketplace/actions/commit-check-action)
[![License: MIT](https://img.shields.io/badge/License-MIT-2c9ccd.svg?labelColor=0b1620)](https://opensource.org/licenses/MIT)
[![Website](https://img.shields.io/badge/Website-commit--check.com-2c9ccd?labelColor=0b1620&logo=data:image/svg%2bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCA2NCA2NCI%2bPHBhdGggZD0iTTIxIDM0TDMwIDQzTDQ3IDIyIiBmaWxsPSJub25lIiBzdHJva2U9IiMyQzlDQ0QiIHN0cm9rZS13aWR0aD0iOCIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIiBzdHJva2UtbGluZWpvaW49InJvdW5kIi8%2bPGNpcmNsZSBjeD0iMjEiIGN5PSIzNCIgcj0iNyIgZmlsbD0iIzBCMTYyMCIgc3Ryb2tlPSIjMkM5Q0NEIiBzdHJva2Utd2lkdGg9IjUiLz48L3N2Zz4K)](https://commit-check.com)

</div>

---

## What it looks like

```text
✖ Commit rejected by Commit Check · 1 check failed

✖ CC001 message failed: updated the parser
  The commit message should follow Conventional Commits. See https://www.conventionalcommits.org
  Suggest: Use <type>(<scope>): <description>, where <type> is one of: feat, fix, docs, style, refactor, test, chore, perf, build, ci
  Docs:    https://commit-check.com/rules/#cc001
```

Every failure names a **stable rule ID**, the value that failed, what to do
about it, and where it is documented — as text, JSON, a job summary, a PR
comment, or an MCP tool call.

## One policy, four places

```
                      cchk.toml
                          │
        ┌─────────────────┼─────────────────┬─────────────────┐
        ▼                 ▼                 ▼                 ▼
  your machine       pre-commit         GitHub App        AI agents
 (commit-check)         hook            or Action           (MCP)
        │                 │                 │                 │
        └─────────────────┴────────┬────────┴─────────────────┘
                                   ▼
                       same rules, same verdict
```

Write the rules once. Every surface reads that same file, so a commit that
passes on a laptop passes in CI — and an agent asking *"would this message be
accepted?"* gets the answer your maintainers actually configured.

## Quick start

Nothing to configure to begin with: the defaults enforce Conventional Commits,
Conventional Branch, and sane subject lengths.

On GitHub, the quickest start is the **[Commit Check App](https://github.com/apps/commit-check)**.
Install it on your organization or account, and every push to a branch and every
pull request gets a check run, with no workflow file. It is free for public
repositories and personal accounts.

To run the checks yourself instead:

```yaml
# .pre-commit-config.yaml — feedback while the message is still being written
repos:
  - repo: https://github.com/commit-check/commit-check
    rev: v2.27.0
    hooks:
      - id: check-message
      - id: check-branch
```

```yaml
# .github/workflows/commit-check.yml — where it becomes a policy, not a suggestion
- uses: commit-check/commit-check-action@v2
  with:
    message: true
    branch: true
    pr-title: true
    pr-comments: true  # needs permissions: pull-requests: write
```

Every rule and option is at **[commit-check.com](https://commit-check.com)**.

## The Commit Check family

| Project | What it is | Use it for |
| --- | --- | --- |
| [**Commit Check App**](https://github.com/apps/commit-check) | GitHub App | Org-wide checks with no workflow file, on every branch push and pull request |
| [**commit-check**](https://github.com/commit-check/commit-check) | Python CLI & pre-commit hook | Local checks, CI pipelines, scripting |
| [**commit-check-action**](https://github.com/commit-check/commit-check-action) | GitHub Action | PR & push validation, job summaries, PR comments |
| [**commit-check-mcp**](https://github.com/commit-check/commit-check-mcp) | Model Context Protocol server | Letting AI agents validate against your rules |
| [**GitLab CI/CD component**](https://gitlab.com/explore/catalog/commit-check/commit-check) | GitLab CI/CD Catalog component | Checking every merge request in GitLab CI |
| [**Bitbucket pipe**](https://bitbucket.org/commit-check/commit-check) | Bitbucket Pipelines pipe | Checking every pull request in a Pipelines step |
| [**commit-check-bitbucket**](https://github.com/commit-check/commit-check-bitbucket) | Bitbucket Cloud merge check | Workspace-wide checks with no pipeline, run on Atlassian |

## What it does not do

- It reads commit **metadata**, not your code. It is not a linter.
- A pre-commit hook can be skipped with `--no-verify`, so only the CI check is
  really a policy — the hook is there to save you the round trip.
- Imperative-mood checking reads a word's *form*, so a subject led by a noun
  that looks like a gerund (`fix: spelling in the docs`) gets reported.

## Where Commit Check fits

Commit metadata rules are usually behind a paid tier: GitHub's
[metadata restrictions](https://docs.github.com/en/enterprise-server@3.11/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/available-rules-for-rulesets#metadata-restrictions)
need Enterprise, and Bitbucket's equivalent is
[Yet Another Commit Checker](https://marketplace.atlassian.com/apps/1211854/yet-another-commit-checker?tab=overview&hosting=datacenter),
a paid Marketplace app. Commit Check is the open alternative — and because the
policy is a file in your repository rather than a settings page, it can be
reviewed, diffed, and rolled back like anything else you version.

- 🔒 **SLSA Level 3 build provenance** — verify any release yourself with
  `gh attestation verify <wheel> --repo commit-check/commit-check`
- 🏢 Runs in repositories across **Apache**, **FreeBSD**, **JUnit**,
  **Cucumber**, **Texas Instruments**, **Mila**, and
  [many more](https://github.com/commit-check/commit-check-action/network/dependents)
- 📖 MIT licensed, actively maintained, and itself following
  [Conventional Commits](https://www.conventionalcommits.org/) and
  [Conventional Branch](https://conventionalbranch.org/)

## Get involved

[Issues](https://github.com/commit-check/commit-check/issues) for bugs and feature
requests · [Discussions](https://github.com/commit-check/commit-check/discussions)
for questions and ideas · [Docs](https://commit-check.com) for everything else.
