# CLAUDE.md

This file provides guidance for AI assistants working in this repository.

## Repository Overview

**Name:** test-test-be-bop
**Status:** Initial / bootstrap state — no source code yet.
**Remote:** `http://local_proxy@127.0.0.1:32429/git/Guacna/test-test-be-bop`

This repository was created in December 2025 and currently contains only a `README.md`. No technology stack, build system, or dependencies have been configured yet.

## Current Structure

```
test-test-be-bop/
├── CLAUDE.md       # This file
└── README.md       # Project title only
```

## Git Conventions

- **Signing:** Commits are signed via SSH (`/home/claude/.ssh/commit_signing_key.pub`). Do not skip signing (`--no-verify` is not allowed).
- **Branch naming:** Feature branches created by Claude must follow the pattern `claude/<description>-<session-id>`.
- **Push:** Always use `git push -u origin <branch-name>`.
- **Never push directly to `master`** without explicit user permission.

## Development Workflow

Since no project structure exists yet, when adding code:

1. Confirm the intended technology stack with the user before scaffolding.
2. Add a `.gitignore` appropriate for the chosen stack.
3. Add dependency management files (`package.json`, `pyproject.toml`, etc.).
4. Set up linting and formatting configuration before writing source files.
5. Add a test framework before writing business logic.
6. Update this `CLAUDE.md` once the stack is established.

## What to Update Here

When the project gains a real structure, update the following sections:

- **Tech stack** — languages, frameworks, runtime versions
- **Install instructions** — how to install dependencies
- **Run instructions** — how to start the dev server
- **Test instructions** — how to run tests and linters
- **Build instructions** — how to produce a production build
- **Key conventions** — coding style, file naming, folder layout
- **CI/CD** — pipeline configuration and required checks
