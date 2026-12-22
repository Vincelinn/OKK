# CLAUDE.md

This file provides guidance to AI assistants (Claude Code and others) working in this repository.

**Last updated:** 2026-05-20

---

## Repository Overview

| Field | Value |
|---|---|
| **GitHub repo** | `vincelinn/okk` |
| **Default branch** | `main` (not yet created on remote — only feature branches exist) |
| **Current state** | Newly initialized. Only this `CLAUDE.md` exists. No source files yet. |
| **Commit count** | 1 (initial `CLAUDE.md` commit: `0c8fbb3`) |

When source code is added, update this file to reflect the actual stack, folder structure, and workflows.

---

## Environment

This repository is used with **Claude Code on the web** (remote execution environment). Key implications:

- The container is ephemeral — always commit and push work before the session ends.
- The `gh` CLI is **not available**. Use GitHub MCP tools (`mcp__github__*`) for all GitHub interactions (PRs, issues, comments, CI status, file browsing).
- Use `git push -u origin <branch-name>` for all pushes.
- After pushing a branch, always create a draft pull request if one doesn't already exist.

---

## Development Branch

Never push directly to `main` or `master` without explicit permission. Always develop on a designated feature branch.

**Observed branch naming pattern** (Claude-generated branches):
```
claude/<short-description>-<random-suffix>
```
Examples seen in this repo:
- `claude/add-claude-documentation-GPPAn`
- `claude/add-claude-documentation-PDfZk`

```bash
git push -u origin <branch-name>
```

---

## Git Conventions

- Write commit messages in the imperative mood: `"Add user auth module"`, not `"Added"` or `"Adding"`.
- Keep commits focused — one logical change per commit.
- Never skip pre-commit hooks (`--no-verify`) unless explicitly instructed.
- Never force-push to shared branches without confirmation.
- Create new commits rather than amending, unless explicitly asked to amend.
- Prefer `git fetch origin <branch>` + `git merge` over `git pull --rebase` unless the team convention differs.

---

## Code Style

_(Update once the technology stack is decided.)_

General principles that apply regardless of stack:

- Prefer clarity over cleverness.
- Don't add features, refactoring, or abstractions beyond what was asked.
- Don't add docstrings or comments to code you didn't change.
- Don't introduce backwards-compatibility shims for code with no existing users.
- Only validate at system boundaries (user input, external APIs) — trust internal guarantees.
- No comments unless the **why** is non-obvious (a hidden constraint, a workaround for a specific bug, a subtle invariant).

---

## File Conventions

- Do not create files unless strictly required for the task.
- Prefer editing existing files over creating new ones.
- Do not create `README.md` or other documentation unless explicitly requested.

---

## Security

- Never introduce command injection, SQL injection, XSS, or other OWASP Top 10 vulnerabilities.
- Never commit secrets, credentials, API keys, or `.env` files.
- Validate all user-facing inputs at system boundaries.

---

## Working with This Repository

### First-time setup

No source files exist yet. Once a stack is chosen, document the setup here. Common patterns:

```bash
# Node.js
npm install

# Python
pip install -r requirements.txt

# Go
go mod download
```

### Running tests

_(Define once a test framework is established.)_

### Building

_(Define once a build process is established.)_

### Linting / formatting

_(Define once a linter/formatter is established.)_

---

## GitHub Interactions

Since the `gh` CLI is unavailable in this environment, use GitHub MCP tools:

| Task | Tool |
|---|---|
| List / read PRs | `mcp__github__list_pull_requests`, `mcp__github__pull_request_read` |
| Create a PR | `mcp__github__create_pull_request` |
| Comment on a PR/issue | `mcp__github__add_issue_comment` |
| Get file contents from remote | `mcp__github__get_file_contents` |
| List branches | `mcp__github__list_branches` |
| Push files | `mcp__github__push_files` (or use local `git push`) |

Use `ToolSearch` to discover additional MCP tools if needed.

---

## AI Assistant Guidelines

- **Read before modifying.** Always read a file before editing it.
- **Match scope.** Only change what was asked — no speculative improvements or refactors.
- **Confirm destructive actions** before executing: deleting files, force-pushing, dropping databases, etc.
- **Don't retry denied tool calls** with the same parameters — investigate why it was denied first.
- **Surface blockers.** When stuck after investigation, tell the user rather than guessing.
- **No backwards-compat shims.** Don't add `# removed`, unused `_var` renames, or re-exported types for deleted code.
- **Commit only when asked.** Never create commits unless the user explicitly requests it.
- **Create draft PRs** after every push to a feature branch (if one doesn't already exist).

---

## Updating This File

Update `CLAUDE.md` whenever:
- The tech stack is decided and dependencies are added.
- Build, test, or lint scripts are defined.
- Non-obvious conventions are established (naming, folder structure, branching strategy).
- New tools or integrations are added (CI/CD, linters, formatters, deployment targets).
- The repository state changes significantly (e.g., first source files committed).
