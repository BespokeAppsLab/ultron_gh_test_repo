# Contributing

Thank you for your interest in contributing! Please read this guide before opening issues
or submitting pull requests.

## Branching

We use a trunk-based development workflow:

- `main` — production-ready code; never commit directly
- `dev` — integration branch; PRs are merged here first
- Feature branches — named `<type>/<short-description>` (e.g., `feat/user-auth`, `fix/login-redirect`)

Branch names should be lowercase and use hyphens as separators. Delete your branch after
it is merged.

## Pull Requests

1. Fork the repo or create a branch off `dev`
2. Make your changes in a focused, logically scoped commit (or small series of commits)
3. Ensure all tests pass and linting is clean before opening a PR
4. Open a PR against `dev` with a clear title and description
5. Reference any related issues using `Closes #<issue-number>` in the PR body
6. Request review from at least one maintainer
7. Address all review comments before the PR is merged

PR titles should follow [Conventional Commits](https://www.conventionalcommits.org/):
`feat:`, `fix:`, `chore:`, `docs:`, `refactor:`, `test:`, etc.

## Code Style

- Follow the conventions established in the existing codebase
- Run `npm run lint` and `npm run format` before committing
- Keep functions small with a single, clear purpose
- Avoid deeply nested logic — prefer early returns and guard clauses
- Write self-documenting code; add comments only where the *why* is non-obvious
- No unused imports, variables, or dead code

## Review

Reviewers aim to respond within one business day. When reviewing:
- Be constructive and specific — explain the *why* behind requested changes
- Approve only when you are confident the change is correct and safe
- Use the "Request changes" state for blocking issues; comments for suggestions

Authors should not merge their own PRs unless explicitly authorized. After approval,
the reviewer or a maintainer will merge.
