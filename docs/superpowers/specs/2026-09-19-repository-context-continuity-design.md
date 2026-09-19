# Repository Context Continuity Design

Date: 2026-09-19
Status: Approved and implemented by GitHub Issue [#1](https://github.com/xuanhao1804/xuanhao1804/issues/1)

## Goal

Make repository knowledge durable across Codex tasks. A new agent must be able to recover the project's purpose, structure, conventions, decisions, work history, current state, and pending work from versioned repository files, Git history, and GitHub Issues without depending on an earlier chat transcript.

## Sources of truth

Sources are applied in this order when they conflict:

1. Current source files and configuration.
2. Current Git state and reachable history.
3. GitHub Issues and Pull Requests linked to the work.
4. Maintained files under `docs/context/`.
5. Other repository documentation.
6. Verified conclusions recovered from Codex task history.

Chat is evidence, not an authority over newer code or configuration. A statement from chat that cannot be confirmed is recorded as unverified rather than completed.

## Bootstrap behavior

For a repository without a root `AGENTS.md`, the setup request serves as the temporary bootstrap instructions. The bootstrap process surveys the repository, Git history, GitHub metadata, and accessible task history before creating:

- `AGENTS.md` as the concise entry point for every future task.
- Stable, current, decision, history, and session context under `docs/context/`.
- A standard Codex task Issue template.
- This design record.

Existing instructions and context are merged rather than replaced. An `AGENTS.override.md` is introduced only when a scoped exception is necessary.

## Context architecture

| File | Responsibility | Update cadence |
| --- | --- | --- |
| `AGENTS.md` | Mandatory workflow and reading order | Only when the workflow changes |
| `docs/context/PROJECT.md` | Stable project facts, architecture, commands, constraints | When stable facts change |
| `docs/context/CURRENT.md` | Short-lived state, active Issue, blockers, baseline, next action | Every repository task |
| `docs/context/DECISIONS.md` | ADR-lite records for durable choices | When a durable decision is made |
| `docs/context/HISTORY.md` | Canonical logical-task index with provenance | When a top-level task completes or is reconstructed |
| `docs/context/sessions/YYYY-MM.md` | Compact monthly outcome journal | Every completed top-level task |

The files intentionally do not duplicate the full Git log or raw chats. Git provides exact diffs; Issues provide task discussion and closure evidence; context files provide a compact navigation layer.

## Chat-history ingestion

When Codex task tools are available, enumerate active and archived tasks and select candidates using repository-specific evidence such as exact Git root, remote URL, owner/name, project identity, branch, commit SHA, Issue, Pull Request, file path, or distinctive module content.

For each relevant task, extract only durable facts: objective, requirements, preferences, scope, acceptance criteria, decisions, outcome, affected areas, verification, related Git/GitHub objects, failures, workarounds, blockers, and unfinished follow-ups. Cross-check every claim against the current tree, Git, and GitHub. Never persist raw transcripts, unstable task IDs, credentials, system prompts, attachment paths, or unrelated personal data.

If task history is unavailable or incomplete, record that evidence limitation and continue with Git, Issues, Pull Requests, and documentation. Lack of accessible chat is not proof that no prior chat existed.

## Canonical task timeline

A logical task is defined by one objective and independently verifiable outcome. Commits, chats, Issues, and Pull Requests are evidence for the task, not separate tasks by default.

Before historical backfill, construct a mapping containing the logical task, original period, evidence sources, existing Issue, Pull Request, assigned commits, outcome, status, proposed action, and grouping rationale. Validate that:

- Every commit in scope is assigned exactly once.
- Missing assignments and duplicate assignments are zero.
- Merge commits are included.
- Existing Issues are reused when they already represent the outcome.
- Independent outcomes are not combined merely because they are close in time.
- Meaningful chat-only decisions, investigations, requirements, and unfinished work are considered.

## Issue lifecycle

Every new top-level task with an independent outcome uses exactly one GitHub Issue. Create it once objective and scope are clear. Clarifications, corrections, verification retries, and follow-ups serving the same outcome remain on that Issue. A new Issue is justified only by a materially different outcome.

Keep the Issue open while work is incomplete or unpushed. Before closing, add a final comment containing the outcome, verification, pushed commit, and Pull Request when applicable. Close only after a successful push. If GitHub is unavailable, continue safe local work, record the synchronization gap in `CURRENT.md`, and leave the task incomplete.

## Historical backfill strategy

Use the commit immediately before the context-continuity implementation as the bootstrap cutoff. Inspect all relevant refs, not only the first-parent history of the current branch. Reconcile commits with existing Issues, Pull Requests, branches, tags, releases, documentation, and verified task evidence.

For a missing historical Issue:

1. Apply the `historical-task` label.
2. Prefix the title with `[Historical]`.
3. State that the record was reconstructed and was not backdated.
4. Record original period, objective, context, scope, outcome, commit/PR links, evidence, current relevance, limitations, and reconstructed status.
5. Add a concise reconstruction comment.
6. Close completed work; keep relevant unfinished work open.

## Context update lifecycle

Before finishing any repository task:

1. Update stable project facts only if they changed.
2. Refresh current state and synchronization status.
3. Append any durable decision.
4. Add or update the canonical history entry.
5. Append a compact monthly session entry.
6. Run proportionate verification and inspect the diff.
7. Stage only task files, commit with the Issue number, and push the upstream branch.
8. Publish the final Issue comment and close only after push.

Session entries committed with their task use `Commit: this commit`; the exact pushed SHA belongs in the Issue comment to avoid a self-referential commit hash.

## Verification

Verification is proportionate to the repository and change. At minimum it checks:

- Required files, headings, relative paths, and links.
- GitHub Issue, commit, and Pull Request links.
- Markdown whitespace and Git diff integrity.
- Complete and unique historical commit assignment.
- Duplicate Issue avoidance and appropriate Issue state.
- Agreement between project facts, current state, decisions, and history.
- Absence of raw chat transcripts, secrets, `.env` values, tokens, temporary attachments, and generated noise.
- Whether a fresh agent can answer the project, architecture, commands, recent work, current work, decisions, Issue workflow, and context-update questions using only repository context.

If a configured build, lint, typecheck, or test command exists, run it. This repository currently has no executable application or configured toolchain, so documentation and Git integrity checks are the relevant baseline.

## Error handling

- **GitHub unavailable:** keep safe local changes, record unsynchronized actions and recovery steps in `CURRENT.md`, and do not claim Issues exist.
- **Commit failure:** preserve the working tree, keep the Issue open, and record the cause and recovery step.
- **Push failure:** preserve the local commit, record its SHA as unpushed, keep the Issue open, and provide the exact recovery command.
- **Task-history access limitation:** continue from repository evidence and state the limitation explicitly.
- **Chat/code conflict:** prefer current code/configuration and mark the older conclusion superseded when useful.
- **Overlapping user changes:** preserve them; stop only when the task cannot be merged safely without overwriting the user's work.

## Security and privacy

- Work only within the current repository and its GitHub project.
- Never store credentials, tokens, authentication output, `.env` contents, system/internal prompts, temporary attachment data, raw transcripts, or unrelated personal data.
- Prefer repository-relative paths in versioned documentation.
- Review staged changes for secrets and unrelated files before every commit.
- Do not rewrite history, force-push, or discard user work as part of this workflow.
