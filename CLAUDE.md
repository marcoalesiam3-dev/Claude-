# CLAUDE.md

This file provides guidance for AI assistants (Claude Code and others) working in this repository. It documents conventions, workflows, and project structure to ensure consistent, high-quality contributions.

---

## Repository Overview

**Repository:** `marcoalesiam3-dev/Claude-`
**Owner:** Marco Alesi (marco.alesi.am3@gmail.com)

This is a new, greenfield repository. As the project grows, update this file to reflect the actual tech stack, directory layout, and workflows that emerge.

---

## Branch Conventions

| Branch pattern | Purpose |
|---|---|
| `main` | Stable, production-ready code |
| `claude/<short-description>` | AI-driven feature or documentation work |
| `feat/<short-description>` | Human-driven feature work |
| `fix/<short-description>` | Bug fixes |
| `chore/<short-description>` | Tooling, config, or dependency updates |

- Never push directly to `main` without a pull request.
- Branch names use lowercase kebab-case.

---

## Commit Message Convention

Follow the [Conventional Commits](https://www.conventionalcommits.org/) standard:

```
<type>(<optional scope>): <short summary>

[optional body — explain WHY, not WHAT]
```

**Types:** `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`, `ci`

Examples:
```
feat(auth): add JWT refresh token rotation
fix(api): handle null response from upstream service
docs: add CLAUDE.md with project conventions
```

- Summary line ≤ 72 characters, imperative mood ("add", not "adds" or "added").
- Body only when the why is non-obvious.

---

## Development Workflow

### For every change

1. Create a branch from `main` following the naming conventions above.
2. Make focused, atomic commits.
3. Push the branch and open a pull request against `main`.
4. Ensure CI passes before merging.

### Pull request checklist

- [ ] Branch is up to date with `main`
- [ ] All tests pass
- [ ] No linting errors
- [ ] CLAUDE.md updated if conventions or structure changed
- [ ] PR description explains *why* the change is needed

---

## AI Assistant Guidelines

### General principles

- **Minimal changes:** Only modify what the task requires. No refactoring, cleanup, or feature additions beyond scope.
- **No comments explaining what code does.** Only add a comment when the *why* is non-obvious (hidden constraint, workaround, subtle invariant).
- **No unnecessary abstractions.** Three similar lines is better than a premature helper function.
- **No error handling for impossible cases.** Trust internal invariants and framework guarantees; validate only at system boundaries.
- **No backwards-compatibility shims** when you can simply change the code.

### Security

- Never introduce command injection, XSS, SQL injection, or other OWASP Top 10 vulnerabilities.
- Never commit secrets, credentials, `.env` files, or API keys.
- Validate all input at system boundaries (user input, external APIs); trust internal code.

### File operations

- Prefer editing existing files over creating new ones.
- Never create `*.md` documentation files unless explicitly requested.
- Always read a file before editing it.

### Git operations

- Never skip hooks (`--no-verify`) unless the user explicitly requests it.
- Never amend published commits; create new commits instead.
- Never force-push to `main`/`master`.
- Stage specific files rather than `git add .` to avoid accidentally committing sensitive files.

### Scope discipline

- Do not push to a branch other than the one designated for the current task.
- Do not open pull requests unless the user explicitly requests one.
- Do not post comments on issues/PRs unless a reply is genuinely necessary.

---

## Project Structure

> This section will be updated as the project evolves.

```
Claude-/
├── CLAUDE.md        ← This file; AI assistant guidance
└── ...              ← Project files added over time
```

---

## Updating This File

Whenever the project gains a significant new component, dependency, or convention, update the relevant section of this file in the same PR. Treat CLAUDE.md as living documentation — stale guidance is worse than no guidance.
