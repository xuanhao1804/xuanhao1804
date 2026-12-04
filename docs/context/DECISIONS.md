# Durable Decisions

This file records only choices that should constrain or inform future work. New entries use ADR-lite fields and are appended rather than rewriting prior decisions; superseded entries remain with an explicit replacement note.

## 2026-09-19 — Store continuity context in the repository and GitHub

- **Decision:** Use `AGENTS.md` as the workflow entry point, `docs/context/` as concise versioned memory, GitHub Issues as the unit of top-level work, and Git history as the exact change record.
- **Context:** Chat history is not guaranteed to remain available to a new Codex task.
- **Rationale:** Repository files and GitHub metadata survive chat deletion, can be reviewed and versioned, and give a fresh agent explicit provenance.
- **Consequences:** Every repository task must start from the context files, use one Issue per independent outcome, update context before completion, and close only after a successful push.
- **Related Issue:** [#1](https://github.com/xuanhao1804/xuanhao1804/issues/1)
- **Related PR:** None.
- **Related commit:** [`db15c08773561359488d1511c43c0f893d78f7f5`](https://github.com/xuanhao1804/xuanhao1804/commit/db15c08773561359488d1511c43c0f893d78f7f5) and this implementation commit.

## 2026-09-19 — Keep context layered and evidence-based

- **Decision:** Separate stable facts, current state, durable decisions, canonical task history, and monthly session outcomes. Treat code/configuration as authoritative and preserve evidence limits instead of inferring unsupported history.
- **Context:** A single large memory file would become stale, duplicate Git history, and blur verified facts with temporary task state.
- **Rationale:** Layering keeps startup context short while retaining traceability. Explicit evidence limits prevent chats or vague commit messages from becoming false project facts.
- **Consequences:** Update only the layer affected by a task, never copy raw transcripts, and mark unconfirmed chat claims as unverified.
- **Related Issue:** [#1](https://github.com/xuanhao1804/xuanhao1804/issues/1)
- **Related PR:** None.
- **Related commit:** [`db15c08773561359488d1511c43c0f893d78f7f5`](https://github.com/xuanhao1804/xuanhao1804/commit/db15c08773561359488d1511c43c0f893d78f7f5) and this implementation commit.

## 2026-12-04 — Use repo-local Light/Dark HUD SVGs inside native GitHub Bento tables *(Superseded on 2026-12-05 by the open Spidey-Minimalist decision below)*

- **Decision:** Replace third-party hero typing banners and icon grids with repo-hosted, transparent-background Light/Dark SVGs under `assets/` paired via `<picture>` inside GitHub-native `<table>` Bento grids, keep clickable navigation in HTML/Markdown outside SVGs, and use `leetcard.jacoblin.cool` (`border=0`) for theme-matched LeetCode stats.
- **Context:** GitHub Flavored Markdown strips `border="0"` and inline CSS on `<table>` (forcing `1px` rectangular cell borders), disables hyperlinks and external `@import` fonts inside `<img>`-loaded SVGs, and treats `#gh-*-mode-only` URL fragments as legacy. Meanwhile the earlier third-party typing SVG, emoji lists, exposed code-block comments, and dark-only LeetCode card looked generic and clashed on Light Mode.
- **Rationale:** Transparent repo-local SVGs eliminate box-inside-a-box double borders, avoid external banner/icon outages, support full `prefers-color-scheme` Light/Dark parity, and keep recruiter-focused work highlights directly editable in Markdown.
- **Consequences:** Superseded during Issue #4 follow-up because boxed table borders and career history felt heavy compared to an open single-column profile.
- **Related Issue:** [#4](https://github.com/xuanhao1804/xuanhao1804/issues/4)
- **Related PR:** None.
- **Related commit:** [`146eb5edb1726550ada76fc2420e959de67d0ed2`](https://github.com/xuanhao1804/xuanhao1804/commit/146eb5edb1726550ada76fc2420e959de67d0ed2).

## 2026-12-05 — Keep profile README open, simple, and free of boxed grids or career history

- **Decision:** Keep `README.md` as an open, borderless single-column profile intro (relying on `harrylee.dev` for career/CV history), preserve `skillicons.dev` and `leetcard.jacoblin.cool` wrapped in `<picture>` for Light/Dark parity, use native `<kbd>` pills for `Currently Exploring`, and limit repo-local SVGs to subtle Light/Dark section dividers (`assets/divider-{light,dark}.svg`).
- **Context:** User feedback on commit `146eb5e` rejected boxed `<table>` borders and career history inside the GitHub README, preferring the airy simplicity of the original profile while removing AI-template boilerplate and visual flaws.
- **Rationale:** Preserves the clean native GitHub feel and vibrant tech icons while eliminating redundant typing/header text, emoji bullet lists, exposed `<!-- -->` code comments, Light/Dark mismatches, and GIF bottom artifacts.
- **Consequences:** `README.md` remains fast to edit in Markdown/HTML with minimal SVG overhead; employer/project history lives on `harrylee.dev` rather than being duplicated on GitHub.
- **Related Issue:** [#4](https://github.com/xuanhao1804/xuanhao1804/issues/4)
- **Related PR:** None.
- **Related commit:** Follow-up commit recorded in Issue #4.
