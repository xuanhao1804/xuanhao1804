# Project Context

Last verified: 2026-12-18

## Purpose and domain

This is the special GitHub profile repository for [`xuanhao1804`](https://github.com/xuanhao1804). GitHub renders its root `README.md` on the account profile. The content presents Harry as a Software Engineer in Hanoi, Vietnam with an open, simple intro layout, links to `harrylee.dev` and `harrylee.dev/blog`, shows his tech stack and LeetCode stats with Light/Dark support, and features a Spider-Man visual motif.

## Stack and runtime

- Content: GitHub Flavored Markdown with minimal HTML alignment (`<img align="right">`, `<br clear="right" />`, `<picture>`, `<kbd>`).
- Local media: `spiderman.gif` (trimmed 77-frame animation) and Light/Dark SVG section dividers (`assets/divider-light.svg`, `assets/divider-dark.svg`).
- Package manager: none.
- Runtime requirement: none; GitHub performs profile rendering.
- Dependency manifests and lockfiles: none.
- Application source, routes, database, API, and executable modules: none.

## Architecture and data flow

`README.md` is the single content entry point. GitHub reads it directly from the default branch and renders it on the profile. The README references repository-local visuals (`spiderman.gif` and `assets/divider-{light,dark}.svg`) plus external SVG icon/stats services (`skillicons.dev`, `leetcard.jacoblin.cool`). There is no application data flow, build artifact, server, or client bundle.

Important paths:

- `README.md` — open profile intro, `<picture>` theme-aware graphics, and links.
- `spiderman.gif` — local animated visual used beside the intro.
- `assets/divider-light.svg`, `assets/divider-dark.svg` — repo-local Light and Dark Spider-HUD hairline dividers.
- `AGENTS.md` — mandatory workflow entry point.
- `docs/context/` — durable project, state, decision, history, and session memory.
- `docs/superpowers/specs/` — approved design records.
- `.github/ISSUE_TEMPLATE/codex-task.md` — standard top-level task template.

## External integrations

- `skillicons.dev` renders the 2×8 technology icon grid (`theme=light` / `theme=dark`).
- `leetcard.jacoblin.cool` renders the Light/Dark LeetCode card (`animation=false`).
- `leetcode.com/u/xuanhao1804/` is the card's destination.
- `www.harrylee.dev` and `www.harrylee.dev/blog` are the linked portfolio and technical blog.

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
- Keep `README.md` simple, open, and focused on a clean intro (avoid boxed table grids or employer/career CV dumps; `harrylee.dev` holds career details).
- Keep the Spider-Man asset repository-local unless an explicit task changes that decision.
- Embedded HTML is intentional where GitHub Markdown layout needs alignment, centering, `<picture>` theme switching, or `<kbd>` pills.
- Preserve useful `alt` text for images.
- Do not add a package/toolchain solely to validate simple documentation changes.
- Do not store secrets, credentials, `.env` values, raw task transcripts, or temporary attachments.
- Use one GitHub Issue per top-level outcome and update repository context before task completion.

## Known constraints

- External cards and icon services may be temporarily unavailable independently of this repository.
- GitHub's Markdown renderer controls the final profile layout; `<picture>` Light/Dark switching follows OS `prefers-color-scheme`.
- GitHub's HTML sanitizer and Camo rewriter parse `<source srcset="...">` as comma-separated image candidates, so commas inside query parameters (such as `skillicons.dev`'s `i=...`) must be percent-encoded as `%2C` to avoid URL truncation on GitHub.
- The repository contains no product code, so verification is structural and visual rather than executable.
