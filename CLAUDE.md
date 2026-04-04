# CLAUDE.md

This file provides guidance to AI assistants (Claude Code and others) working in this repository.

## Repository Overview

**Repository:** `vincelinn/okk`
**State:** Newly initialized — no source files exist yet. This CLAUDE.md was created as the first commit to establish conventions before development begins.

When source code is added, update this file to reflect the actual stack, structure, and workflows.

---

## Development Branch

Always develop on the designated feature branch. Never push directly to `main` or `master` without explicit permission.

```
git push -u origin <branch-name>
```

---

## Git Conventions

- Write clear, descriptive commit messages in the imperative mood (e.g., "Add user auth module", not "Added" or "Adding").
- Keep commits focused — one logical change per commit.
- Never skip pre-commit hooks (`--no-verify`) unless explicitly instructed.
- Never force-push to shared branches without confirmation.
- Prefer `git fetch` + `git merge` over `git pull --rebase` unless the team convention differs.

---

## Code Style

_(Update this section once the technology stack is decided.)_

General principles to follow regardless of stack:

- Prefer clarity over cleverness.
- Don't add features, refactoring, or abstractions beyond what was asked.
- Don't add docstrings/comments to code you didn't change.
- Don't introduce backwards-compatibility shims for code that has no existing users.
- Only validate at system boundaries (user input, external APIs) — trust internal guarantees.

---

## File Conventions

- Do not create files unless strictly required for the task.
- Prefer editing existing files over creating new ones.
- Do not create `README.md` or other documentation unless explicitly requested.

---

## Security

- Never introduce command injection, SQL injection, XSS, or other OWASP Top 10 vulnerabilities.
- Never commit secrets, credentials, or `.env` files.
- Validate all user-facing inputs at system boundaries.

---

## Working with This Repository

### First-time setup

Since no project files exist yet, the setup steps will be defined once the stack is chosen. Common patterns:

```bash
# Node.js projects
npm install

# Python projects
pip install -r requirements.txt

# Go projects
go mod download
```

### Running tests

_(Define once a test framework is established.)_

### Building

_(Define once a build process is established.)_

---

## AI Assistant Guidelines

- Read files before modifying them.
- Confirm before taking destructive or irreversible actions (deleting files, force-pushing, dropping databases, etc.).
- Do not retry a denied tool call with the same parameters — investigate why it was denied.
- When stuck after investigation, surface the blocker to the user rather than guessing.
- Match the scope of changes to what was actually requested — no speculative improvements.
- Mark tasks complete immediately after finishing them, not in batches.

---

## Updating This File

Update CLAUDE.md whenever:
- The tech stack is decided and dependencies are added.
- Build, test, or lint scripts are defined.
- Non-obvious conventions are established (naming, folder structure, branching strategy, etc.).
- New tools or integrations are added (CI/CD, linters, formatters, etc.).
