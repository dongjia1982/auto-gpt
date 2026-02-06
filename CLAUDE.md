# CLAUDE.md — AI Assistant Guide for auto-gpt

## Repository Overview

**Repository**: `dongjia1982/auto-gpt`
**Status**: Newly initialized — no source code has been committed yet.

This file serves as the canonical reference for AI assistants working in this repository. Update it as the project evolves.

---

## Project Structure

> _To be updated once source code is added._

```
auto-gpt/
├── CLAUDE.md          # This file — AI assistant guide
└── .git/              # Git metadata
```

---

## Getting Started

### Prerequisites

> _To be documented when dependencies are introduced._

### Setup

```bash
git clone <repo-url>
cd auto-gpt
# Install dependencies (TBD)
```

---

## Development Workflows

### Branching

- Feature branches: `claude/<description>-<session-id>`
- Always push with: `git push -u origin <branch-name>`
- Never force-push to `main` or `master`

### Commits

- Write clear, descriptive commit messages
- Use imperative mood (e.g., "Add feature" not "Added feature")
- Keep commits focused — one logical change per commit

### Testing

> _To be documented when a test framework is adopted._

### Linting & Formatting

> _To be documented when linting/formatting tools are configured._

### Building

> _To be documented when a build system is set up._

---

## Key Conventions

### General

- Keep code simple and focused — avoid over-engineering
- Prefer editing existing files over creating new ones
- Do not introduce security vulnerabilities (OWASP top 10)
- Do not commit secrets, credentials, or `.env` files

### When Adding Code

- Follow the existing style of the codebase once established
- Add tests for new functionality
- Update this CLAUDE.md when project structure or workflows change

---

## Architecture

> _To be documented as the project architecture takes shape._

---

## Common Tasks

| Task | Command |
|------|---------|
| Run tests | TBD |
| Lint | TBD |
| Format | TBD |
| Build | TBD |
| Start dev server | TBD |

---

## Notes for AI Assistants

1. **Read before editing** — Always read a file before modifying it
2. **Track tasks** — Use TodoWrite to plan and track multi-step work
3. **Minimize changes** — Only change what is directly requested
4. **Update CLAUDE.md** — When you add significant structure, dependencies, or workflows, update this file to reflect the current state
5. **No guessing** — If unsure about project conventions, check existing code and config files first
