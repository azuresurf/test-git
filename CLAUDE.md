# CLAUDE.md

This file provides guidance to AI assistants (Claude Code and others) working in this repository.

## Repository Overview

**Repository:** azuresurf/test-git
**Status:** New / empty repository. This CLAUDE.md was created as the first commit to establish conventions before development begins.

## Branch Strategy

- `main` — stable, production-ready code
- `claude/<description>-<session-id>` — AI-assisted feature/fix branches (e.g. `claude/add-claude-documentation-1YVqg`)
- Feature branches should be short-lived and merged via pull request

### Git Conventions

- Always develop on the designated feature branch; **never push directly to `main`**
- Use `git push -u origin <branch-name>` for first push
- Branch names that start with `claude/` and end with a session ID are created by AI assistants — do not reuse them
- Write clear, imperative commit messages (e.g. `Add user authentication`, not `Added` or `Adding`)
- Include a summary line ≤72 characters; add a blank line before the body if more detail is needed

## Development Workflow

1. **Create / switch to your branch** before making any changes
2. **Read existing code** before modifying it — avoid proposing changes to files you haven't read
3. **Make focused, minimal changes** — only change what is directly required by the task
4. **Commit incrementally** — small, logical commits are easier to review and revert
5. **Push and open a PR** when the work is ready for review

## Code Style & Conventions

Since the codebase is new, the following defaults apply until a language/framework is established:

- Prefer clarity over cleverness
- Avoid over-engineering: do not add abstractions, error handling, or configuration for hypothetical future needs
- Do not add comments unless the logic is non-obvious
- Do not add docstrings or type annotations to code you did not write or change
- Keep functions small and single-purpose

## File & Directory Layout (to be populated as the project grows)

```
/               — repository root
CLAUDE.md       — this file; update when conventions change
```

Update this section once a project structure is established.

## Testing

No test framework has been configured yet. When one is added:
- Document the test command here (e.g. `npm test`, `pytest`, `go test ./...`)
- All tests must pass before merging to `main`
- Do not skip or disable tests to force a merge

## Security Guidelines

- Do not commit secrets, credentials, API keys, or `.env` files
- Validate all user-supplied input at system boundaries
- Avoid common vulnerabilities: SQL injection, XSS, command injection (OWASP Top 10)
- If you discover a security issue, note it prominently in the PR description

## AI Assistant Instructions

- **Read files before editing them** — never modify code you haven't read
- **Prefer editing existing files** over creating new ones
- **Do not create documentation files** (README, CLAUDE.md, etc.) unless explicitly asked
- **Confirm before destructive actions**: force-push, hard reset, branch deletion, dropping data
- **Do not push to `main`** without explicit user instruction
- When a task is unclear, ask rather than guess
- Keep solutions simple — the minimum complexity needed for the current task
- After completing work, verify the branch is correct and the push succeeded

## Updating This File

Keep CLAUDE.md current as the project evolves:
- Add the chosen language/framework and its toolchain commands
- Document test, lint, and build commands as they are introduced
- Record any project-specific conventions that differ from the defaults above
