# CLAUDE.md

This file provides guidance for AI assistants (such as Claude) working in this repository.

## Repository Overview

**Name:** test
**Owner:** unihiko
**Purpose:** A minimal test/sandbox repository, initially created for general testing purposes.

## Repository Structure

```
test/
├── README.md     # Project description (minimal)
└── CLAUDE.md     # This file — AI assistant guidance
```

This repository is intentionally bare. There are no source files, build systems, frameworks, or dependencies at this time.

## Git Conventions

- **Default branch:** `master`
- **Remote:** `origin`
- **Commit style:** Short, descriptive imperative messages (e.g. `Add feature X`, `Fix bug in Y`)

### Branch naming

Feature branches follow the pattern:
```
claude/<short-description>-<session-id>
```

### Pushing changes

Always push with upstream tracking:
```bash
git push -u origin <branch-name>
```

## Development Workflow

Since this repository has no build system or tooling configured, the general workflow is:

1. Create or checkout a branch for your work
2. Make changes
3. Commit with a clear message
4. Push to the remote branch

## Adding Code to This Repository

If code is added in the future, follow these conventions:

### General
- Keep files focused and small
- Prefer clear, readable code over clever one-liners
- Delete unused code rather than commenting it out

### Documentation
- Update `README.md` when the project's purpose or usage changes
- Update this `CLAUDE.md` when tooling, structure, or conventions change

### Testing
- Add tests alongside any new logic
- Document how to run tests in `README.md` once a test framework is chosen

## Notes for AI Assistants

- This repository is currently a blank slate — no assumptions should be made about language, framework, or tooling unless files are present that indicate otherwise.
- Before making changes, always check the current repository state with `git status` and review existing files.
- Do not introduce dependencies or configuration files unless explicitly requested.
- When in doubt, ask for clarification rather than making assumptions about intended direction.
