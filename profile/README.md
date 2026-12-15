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


<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/commit-check/.github/main/branding/adopters-dark.png">
  <img src="https://raw.githubusercontent.com/commit-check/.github/main/branding/adopters-light.png" alt="In the CI of Apache, FreeBSD, JUnit, Cucumber, Texas Instruments, Mila, Istio Ecosystem, OpenDriveLab, Open Visual Cloud" width="600">
</picture>

<sub><a href="https://github.com/commit-check/commit-check-action/network/dependents">and many more →</a></sub>

</div>

## Get started

Install the **[Commit Check App](https://github.com/apps/commit-check)** on your
organization or account: every push and pull request gets a check run, with no
workflow file. Free for public repositories and personal accounts.

To catch a bad message before it is even committed, add the hook:

```yaml
# .pre-commit-config.yaml
repos:
  - repo: https://github.com/commit-check/commit-check
    rev: v2.27.0
    hooks:
      - id: check-message
      - id: check-branch
```

## Where it runs

One `cchk.toml`, the same rules and the same verdict everywhere:

| Project | Use it for |
| --- | --- |
| [**Commit Check App**](https://github.com/apps/commit-check) | Org-wide checks on every push and pull request, no workflow file |
| [**commit-check**](https://github.com/commit-check/commit-check) | The CLI and pre-commit hook, for local checks and any CI |
| [**commit-check-action**](https://github.com/commit-check/commit-check-action) | GitHub Actions, with job summaries and PR comments |
| [**commit-check-mcp**](https://github.com/commit-check/commit-check-mcp) | Letting AI agents check against your rules |
| [**GitLab component**](https://gitlab.com/explore/catalog/commit-check/commit-check) | Every merge request in GitLab CI |
| [**Bitbucket pipe**](https://bitbucket.org/commit-check/commit-check) | Every pull request in Bitbucket Pipelines |
| [**commit-check-bitbucket**](https://github.com/commit-check/commit-check-bitbucket) | Workspace-wide merge checks on Bitbucket Cloud |

<div align="center">
<sub>
<a href="https://commit-check.com">Docs</a> ·
<a href="https://github.com/commit-check/commit-check/issues">Issues</a> ·
<a href="https://github.com/commit-check/commit-check/discussions">Discussions</a> ·
MIT licensed · SLSA Level 3 build provenance
</sub>
</div>
