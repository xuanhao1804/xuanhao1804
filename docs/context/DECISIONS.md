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
