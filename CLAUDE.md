# CLAUDE.md — AI Assistant Guide for auto-gpt

## Project Overview

This repository is an **Auto-GPT** project — an autonomous AI agent platform inspired by the
[Significant-Gravitas/AutoGPT](https://github.com/Significant-Gravitas/AutoGPT) ecosystem. The goal
is to build autonomous AI agents that can plan, execute multi-step tasks, and interact with external
tools and APIs with minimal human intervention.

**Status:** This project is in early development. The repository is being bootstrapped and the
structure below represents the intended architecture and conventions to follow as the codebase grows.

## Repository Structure

```
auto-gpt/
├── CLAUDE.md              # This file — guidance for AI assistants
├── README.md              # Project documentation and setup instructions
├── autogpt_platform/      # Platform services (backend, frontend, infrastructure)
│   ├── backend/           # FastAPI-based backend service
│   ├── frontend/          # Next.js + TypeScript frontend
│   ├── autogpt_libs/      # Shared Python libraries and utilities
│   ├── db/                # Database migrations and Docker configs
│   ├── docker-compose.yml # Container orchestration
│   └── Makefile           # Build automation shortcuts
├── classic/               # Classic/standalone agent implementations
│   ├── original_autogpt/  # Original Auto-GPT agent
│   ├── forge/             # Core autonomous agent framework
│   ├── benchmark/         # Agent performance benchmarking
│   └── frontend/          # Classic agent UI
├── docs/                  # Project documentation
├── assets/                # Static assets (images, etc.)
└── .github/               # CI/CD workflows and issue templates
```

## Tech Stack

| Layer        | Technology                              |
| ------------ | --------------------------------------- |
| Language     | Python (primary), TypeScript (frontend) |
| Backend      | FastAPI, Pydantic                       |
| Frontend     | Next.js, React, TypeScript, Tailwind CSS|
| Database     | PostgreSQL (via Supabase)               |
| Cache/Queue  | Redis, RabbitMQ                         |
| Containers   | Docker, Docker Compose                  |
| Package Mgmt | Poetry (Python), pnpm (frontend)        |
| Testing      | pytest (backend), Playwright (frontend) |
| Linting      | ruff, pre-commit hooks                  |

### Version Requirements

- Python >= 3.10
- Node.js >= 16.x
- Docker Engine >= 20.10.0
- Docker Compose >= 2.0.0

## Development Workflows

### Initial Setup

```bash
# Clone and enter the repository
git clone <repo-url> && cd auto-gpt

# Backend setup (Python)
cd autogpt_platform/backend
poetry install
cp .env.example .env  # Configure environment variables

# Frontend setup
cd ../frontend
pnpm install
```

### Running the Project

```bash
# Full stack via Docker
cd autogpt_platform
docker compose up -d

# Or run services individually:
# Backend
cd autogpt_platform/backend
poetry run uvicorn app.main:app --reload

# Frontend
cd autogpt_platform/frontend
pnpm dev
```

### Code Formatting

```bash
# Python
poetry run format    # Auto-format Python code
poetry run lint      # Check linting

# Frontend
pnpm format          # Auto-format TypeScript/JS
pnpm lint            # Check linting
```

### Running Tests

```bash
# Backend tests (requires Docker PostgreSQL)
cd autogpt_platform/backend
poetry run test

# Frontend tests
cd autogpt_platform/frontend
pnpm test            # Unit tests
pnpm test-ui         # Playwright E2E tests
```

## Coding Conventions

### Python (Backend)

- Use **type hints** on all function signatures and return types
- Use **Pydantic models** for request/response schemas and data validation
- Follow PEP 8; formatting is enforced by `ruff`
- Keep functions focused and small; prefer composition over inheritance
- Use `async/await` for I/O-bound operations in FastAPI endpoints
- Write docstrings for public functions and classes
- Avoid `Any` type; use specific types or `Union` when needed

### TypeScript (Frontend)

- Use **function declarations** (not arrow functions) for components and handlers
- Structure pages as: `page.tsx` + `usePageHook.ts` + `helpers.ts`
- Use **Tailwind CSS exclusively** with design tokens for styling — no inline styles or CSS modules
- Avoid `any` type; prefer `unknown` and narrow with type guards
- No barrel files or `index.ts` re-exports
- Use the design system components; avoid legacy components
- Generate API hooks from the backend schema rather than writing them manually

### General

- Keep commits atomic and focused on a single concern
- Use **conventional commit** format: `type(scope): description`
  - Types: `feat`, `fix`, `refactor`, `test`, `docs`, `ci`, `dx`
  - Scopes: `backend`, `frontend`, `platform`, `libs`
  - Example: `feat(backend): add user authentication endpoint`
- Write tests for new features and bug fixes
- Validate all user input at system boundaries
- Never commit secrets, API keys, or `.env` files

## Architecture Patterns

### Agent Architecture

Auto-GPT agents follow a **plan-execute-reflect** loop:

1. **Plan** — Break down goals into actionable steps
2. **Execute** — Run steps using available tools/commands
3. **Reflect** — Evaluate results and adjust the plan

### Platform Architecture

The platform follows a **microservice-oriented** design:

- **Backend API** — FastAPI service handling agent orchestration, auth, and data
- **Task Executor** — Processes async agent tasks via RabbitMQ
- **WebSocket Server** — Real-time communication with frontends
- **Frontend** — Next.js app for building and monitoring agents
- **Graph Templates** — Pre-built agent workflow templates

### Data Flow

```
User → Frontend → Backend API → Task Queue (RabbitMQ)
                                      ↓
                              Task Executor → LLM APIs
                                      ↓
                              Results → Redis Cache → WebSocket → Frontend
```

## Key Conventions for AI Assistants

### Before Making Changes

1. **Read before editing** — Always read a file before modifying it
2. **Understand context** — Explore related files to understand how a component fits
3. **Check for tests** — Look for existing test files before adding new ones
4. **Review imports** — Understand the dependency graph of what you're changing

### When Writing Code

1. **Minimal changes** — Only change what is necessary; avoid drive-by refactors
2. **Match existing style** — Follow the patterns already established in the file
3. **No over-engineering** — Don't add abstractions for hypothetical future needs
4. **Security first** — Validate user IDs on data access, sanitize inputs, use parameterized queries
5. **Test your changes** — Run the relevant test suite after making changes

### When Committing

1. Use conventional commit format (see above)
2. Stage specific files, not `git add .`
3. Never commit `.env`, credentials, or generated files
4. Write clear commit messages explaining *why*, not just *what*

### Pull Request Standards

1. Fill out the PR template completely
2. Keep PRs focused — one feature or fix per PR
3. Ensure all tests pass before requesting review
4. Validate that protected routes check user authentication
5. Verify data access patterns include proper user ID validation

## Environment Variables

Key environment variables to configure (typically in `.env`):

| Variable             | Purpose                          |
| -------------------- | -------------------------------- |
| `OPENAI_API_KEY`     | OpenAI API access                |
| `DATABASE_URL`       | PostgreSQL connection string     |
| `REDIS_URL`          | Redis connection string          |
| `RABBITMQ_URL`       | RabbitMQ connection string       |
| `SUPABASE_URL`       | Supabase project URL             |
| `SUPABASE_KEY`       | Supabase API key                 |
| `NEXT_PUBLIC_API_URL`| Backend API URL for frontend     |

**Never commit these values. Use `.env.example` as a template.**

## Troubleshooting

| Issue                        | Solution                                              |
| ---------------------------- | ----------------------------------------------------- |
| Docker containers won't start| Check Docker daemon is running; verify port conflicts  |
| Poetry install fails         | Ensure Python >= 3.10; try `poetry env remove --all`  |
| Frontend build errors        | Clear `node_modules` and `.next`; run `pnpm install`  |
| Database connection refused  | Verify PostgreSQL container is running and healthy     |
| Tests fail on fresh setup    | Run database migrations first; check `.env` config    |

## References

- [AutoGPT GitHub](https://github.com/Significant-Gravitas/AutoGPT) — Upstream reference project
- [AutoGPT Documentation](https://docs.agpt.co/) — Official platform documentation
- [FastAPI Docs](https://fastapi.tiangolo.com/) — Backend framework
- [Next.js Docs](https://nextjs.org/docs) — Frontend framework
- [Conventional Commits](https://www.conventionalcommits.org/) — Commit message standard
