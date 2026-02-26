# CLAUDE.md — AI Assistant Guide for `keears-cpu/math`

This file provides context and instructions for AI assistants (e.g., Claude Code) working in this repository.

---

## Repository Overview

- **Repository:** `keears-cpu/math`
- **Purpose:** Mathematics library / project (details TBD as code is added)
- **Status:** Initialized — `CLAUDE.md` committed; no source code yet.

> Update this section once the project scope, language, and architecture are established.

---

## Repository Structure

```
math/
└── CLAUDE.md          # This file (only committed file)
```

As the project grows, this section should be updated to reflect the actual layout, e.g.:

```
math/
├── CLAUDE.md
├── README.md
├── src/               # Source code
├── tests/             # Test suite
├── docs/              # Documentation
└── <build config>     # e.g., Makefile, CMakeLists.txt, pyproject.toml, package.json
```

---

## Git Workflow

### Branch Naming

- Feature/AI branches follow the pattern: `claude/<description>-<session-id>`
- Example: `claude/claude-md-mm397ewcdhei7fn5-ffWf0`
- Never push directly to `main` or `master` without an explicit pull request.

### Standard Git Operations

```bash
# Always push with tracking
git push -u origin <branch-name>

# Fetch a specific branch
git fetch origin <branch-name>

# Pull latest from a branch
git pull origin <branch-name>
```

### Commit Messages

Use clear, descriptive commit messages:

```
<type>: <short summary>

<optional body explaining why, not what>
```

Types: `feat`, `fix`, `docs`, `refactor`, `test`, `chore`

Examples:
- `feat: add matrix multiplication module`
- `fix: correct off-by-one in fibonacci sequence`
- `docs: update CLAUDE.md with project structure`

### Push Retry Policy

If `git push` fails due to a **network error**, retry with exponential backoff:

| Attempt | Wait Before Retry |
|---------|-------------------|
| 1st     | 2 seconds         |
| 2nd     | 4 seconds         |
| 3rd     | 8 seconds         |
| 4th     | 16 seconds        |

Do **not** retry on permission/authentication errors (403, 401) — investigate root cause first.

---

## Development Workflow

### Before Making Changes

1. Confirm you are on the correct feature branch (never work directly on `main`).
2. Fetch the latest changes: `git fetch origin <branch>`
3. Read existing source files before modifying them.

### Making Changes

1. Prefer editing existing files over creating new ones.
2. Keep changes focused — avoid refactoring unrelated code.
3. Do not add docstrings, comments, or type annotations to code you did not write.
4. Avoid over-engineering: write the minimum code needed to satisfy the requirement.

### After Making Changes

1. Run the test suite (see [Testing](#testing) below).
2. Stage specific files — avoid `git add -A` or `git add .` to prevent accidentally committing secrets or build artifacts.
3. Commit with a descriptive message.
4. Push to the feature branch.

---

## Testing

> This section should be updated once a test framework is chosen and configured.

**Placeholder — fill in once the project language/framework is established:**

```bash
# Python example
pytest tests/

# Node.js example
npm test

# C/C++ example
make test
# or
ctest
```

Key principles:
- Always run the full test suite before pushing.
- If tests fail, do not proceed with the push — fix the failures first.
- Do not bypass test hooks (e.g., `--no-verify`).

---

## Build & Run

> This section should be updated once a build system is configured.

**Placeholder:**

```bash
# Install dependencies
# <fill in, e.g., pip install -e ., npm install, cmake .., etc.>

# Build
# <fill in>

# Run
# <fill in>
```

---

## Code Conventions

> Update with language-specific conventions once the project language is determined.

### General

- Keep functions small and focused.
- Avoid duplication — but don't prematurely abstract.
- Write readable code; only add comments where logic is non-obvious.
- Never commit secrets, credentials, or API keys.

### Security

- Validate all external input at system boundaries (user input, API responses).
- Avoid known vulnerability patterns: SQL injection, command injection, XSS, path traversal.
- Use parameterized queries and safe APIs.

---

## Configuration

| File | Purpose |
|------|---------|
| `.git/config` | Git remote and signing configuration |
| `CLAUDE.md` | This file — AI assistant guide |

Remote:
```
http://local_proxy@127.0.0.1:51322/git/keears-cpu/math
```

---

## Notes for AI Assistants

1. **This repository has one commit** (`e80e876`): `CLAUDE.md` only. No source code yet. Update this file as the project evolves.
2. **Always work on the designated feature branch** (`claude/...`). Never push to `main` without permission.
3. **Do not guess URLs** or fabricate file paths — only reference files that exist.
4. **Ask before destructive operations**: `git reset --hard`, `git push --force`, dropping tables, deleting files.
5. **Confirm scope** before making sweeping changes. A bug fix should not become a refactor.
6. **Update this file** whenever significant architectural decisions are made, new tools/frameworks are added, or workflows change.
