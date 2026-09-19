# Project Context

Last verified: 2026-09-19

## Purpose and domain

This is the special GitHub profile repository for [`xuanhao1804`](https://github.com/xuanhao1804). GitHub renders its root `README.md` on the account profile. The content presents Harry as a full-stack developer and GenAI explorer, links to a portfolio and LeetCode profile, and displays technology and activity graphics.

## Stack and runtime

- Content: GitHub Flavored Markdown with embedded HTML.
- Local media: `spiderman.gif`.
- Package manager: none.
- Runtime requirement: none; GitHub performs profile rendering.
- Dependency manifests and lockfiles: none.
- Application source, routes, database, API, and executable modules: none.

## Architecture and data flow

`README.md` is the single content entry point. GitHub reads it directly from the default branch and renders it on the profile. The README references one repository-local GIF and several remote image services. There is no application data flow, build artifact, server, or client bundle.

Important paths:

- `README.md` — profile content and embedded external graphics.
- `spiderman.gif` — local visual used by the README.
- `AGENTS.md` — mandatory Codex workflow entry point.
- `docs/context/` — durable project, state, decision, history, and session memory.
- `docs/superpowers/specs/` — approved design records.
- `.github/ISSUE_TEMPLATE/codex-task.md` — standard top-level task template.

## External integrations

- `readme-typing-svg.demolab.com` renders the animated heading.
- `skillicons.dev` renders the technology icon grid.
- `github-readme-leetcode-card.romitsagu.com` renders the LeetCode card.
- `leetcode.com/u/xuanhao1804/` is the card's destination.
- `www.harrylee.dev` is the linked portfolio.

Remote graphics are availability dependencies only; no credentials or API keys are stored.

## Commands

There is no install, development server, build, lint, typecheck, or automated test command because the repository is static profile content with no configured toolchain.

Repository-level verification:

```powershell
git diff --check
git status --short --branch
```

For documentation changes, also validate required headings, repository-relative paths, Markdown links, GitHub URLs, and the rendered README or Markdown preview when presentation changes.

## CI/CD and deployment

- CI/CD workflows: none configured.
- Deployment: implicit GitHub profile rendering from the default branch `main`.
- Releases and tags: none as of the last verification.

## Conventions and invariants

- Keep the profile entry point at the repository root as `README.md`.
- Keep the Spider-Man asset repository-local unless an explicit task changes that decision.
- Embedded HTML is intentional where GitHub Markdown layout needs alignment or centering.
- Preserve useful `alt` text for images.
- Do not add a package/toolchain solely to validate simple documentation changes.
- Do not store secrets, credentials, `.env` values, raw task transcripts, or temporary attachments.
- Use one GitHub Issue per top-level outcome and update repository context before task completion.

## Known constraints

- External cards and icon services may be temporarily unavailable independently of this repository.
- GitHub's Markdown renderer controls the final profile layout; local Markdown previews may differ slightly.
- The repository contains no product code, so verification is structural and visual rather than executable.
