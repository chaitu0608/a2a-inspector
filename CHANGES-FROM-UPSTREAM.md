# Changes from upstream

This repository is a copy of **[a2aproject/a2a-inspector](https://github.com/a2aproject/a2a-inspector)**, taken at upstream commit [`af596c541b85`](https://github.com/a2aproject/a2a-inspector/commit/af596c541b85392db6cbf9abe099f97b707a5fb9) (2026-11-25). It is maintained by Chaitanya Dhamdhere for [Agent Stack](https://github.com/chaitu0608/agent-stack). The original LICENSE and every copyright notice are kept.

Everything that differs from that commit is listed below. This list was generated from a file-by-file comparison: **180 files are identical to upstream**.

## Modified (3)

| File | Change |
|---|---|
| `.github/CODEOWNERS` | Replaced: the upstream code owners do not maintain this copy. |
| `CONTRIBUTING.md` | Replaced: contributions to the tool itself go upstream. |
| `README.md` | A short header was added at the top (maintainer, upstream link, license). The upstream README follows unchanged. |

## Added (5)

| File | Purpose |
|---|---|
| `.claude/skills/a2a-inspector/SKILL.md` | Claude Code skill for using this tool (written for Agent Stack). |
| `.github/workflows/secret-scan.yml` | Report-only gitleaks secret scan on push and weekly. |
| `AGENT-STACK.md` | How this tool fits an agent swarm: install, quick start, wiring (written for Agent Stack). |
| `CHANGES-FROM-UPSTREAM.md` | This file. |
| `TESTING.md` | Results of running this repository's own build and tests. |

## Removed (10)

Only the upstream owners' own project setup was left out: their CI and release workflows (which need their secrets and accounts), issue and pull-request templates, funding and code-owner files, and their code of conduct and security contacts. No source code, tests or documentation of the tool were removed.

| Path | Files |
|---|---|
| `.github/ISSUE_TEMPLATE` | 2 |
| `.github/PULL_REQUEST_TEMPLATE.md` | 1 |
| `.github/dependabot.yml` | 1 |
| `.github/workflows` | 4 |
| `CODE_OF_CONDUCT.md` | 1 |
| `SECURITY.md` | 1 |

## Verify it yourself

```bash
git clone https://github.com/a2aproject/a2a-inspector.git upstream && git -C upstream checkout af596c541b85392db6cbf9abe099f97b707a5fb9
diff -rq --exclude=.git upstream .
```
