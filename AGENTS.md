# Repository Instructions

## Start every task

1. Read `docs/context/PROJECT.md` and `docs/context/CURRENT.md`.
2. Read relevant entries in `docs/context/DECISIONS.md` when the work touches an established choice.
3. Read `docs/context/HISTORY.md` when the work depends on prior outcomes, Issue provenance, or commit grouping.
4. If `.codegraph/` exists and architecture must be understood, use CodeGraph before broad search or source reading.
5. Treat current source and configuration as authoritative when documentation is stale.
6. Preserve unrelated user changes; never discard them to complete a task.

## One task, one GitHub Issue

- Give each new top-level objective with an independent outcome exactly one GitHub Issue once scope is clear.
- Reuse that Issue for clarifications, fixes, verification retries, and follow-ups serving the same outcome.
- Create a new Issue only for a materially different outcome. Do not create Issues per commit or substep.
- Keep the Issue open until the work is complete and pushed.
- Before closing, comment with the outcome, verification, pushed commit, and Pull Request if any.
- If GitHub is unavailable, continue safe local work, record the synchronization gap in `docs/context/CURRENT.md`, and report it without pretending synchronization succeeded.

## Keep context current

Before finishing every repository task:

- Update `docs/context/PROJECT.md` only when stable project facts change.
- Refresh `docs/context/CURRENT.md` with the actual branch, Issue, work state, blockers, verification baseline, synchronization gaps, and next action.
- Append to `docs/context/DECISIONS.md` only for durable decisions.
- Update `docs/context/HISTORY.md` when a logical task is completed, reconstructed, or materially re-scoped.
- Append a concise entry to `docs/context/sessions/YYYY-MM.md`; use `Commit: this commit` when the session entry is committed with the work.
- Store conclusions and outcomes, never raw transcripts, secrets, tokens, `.env` values, internal prompts, temporary attachments, or unrelated personal data.
- Keep context compact; do not duplicate the full Git log.

## Verify and publish

- Run verification proportionate to the change and inspect the full diff for secrets, stale claims, generated noise, and unrelated files.
- Stage only files belonging to the task and create focused commits that reference the Issue number.
- Push the current upstream branch automatically unless the user explicitly says not to push. Never force-push.
- If commit or push fails, preserve the work, keep the Issue open, document the blocker and exact recovery step in `docs/context/CURRENT.md`, and report it.
