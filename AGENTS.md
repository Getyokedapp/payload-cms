# Payload CMS — Agent Guidelines

Read `CLAUDE.md` for the repository's implementation guidance.

## Pull Requests

- Use a feature branch and pull request. Do not push directly to `main`, bypass hooks, or rewrite another contributor's branch.
- Run the checks required by the changed package before handing off a pull request.
- Wait for repository CI and the internal `AI Code Review` check. Fix valid blocking findings, push a fix, and wait for that check again.
- Do not wait for CodeRabbit, Codex, or another external AI reviewer. If it has already reported feedback, assess it and fix valid defects. Its pending, failed, unavailable, or unresolved result does not block merge.
- Human `CHANGES_REQUESTED` reviews still block merging. Never use an admin bypass.
