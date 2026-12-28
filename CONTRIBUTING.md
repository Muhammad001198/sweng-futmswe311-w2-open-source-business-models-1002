# Contributing to CampusRide

CampusRide is an open-source campus shuttle tracking system that helps students see where their bus is and when it will arrive. The project is at the planning stage, and contributions are welcome.

By taking part, you agree to follow our [Code of Conduct](CODE_OF_CONDUCT.md).

## Ways to contribute
- Report a bug using the **Bug Report** template.
- Suggest an idea using the **Feature Request** template.
- Improve documentation, design, code or tests.

## Getting started
1. Check existing issues to avoid duplicates.
2. Comment on the issue you want to work on.
3. Fork the repository.
4. Create a new branch from `main`.

## Branch naming
Use `type/short-description` in lowercase, with words separated by hyphens.

| Prefix | Use | Example |
|---|---|---|
| `feature/` | New functionality | `feature/bus-tracking` |
| `fix/` | Bug fixes | `fix/login-error` |
| `docs/` | Documentation | `docs/setup-guide` |
| `refactor/` | Code restructuring | `refactor/route-service` |
| `test/` | Tests | `test/login` |

Do not push directly to `main`.

## Commit messages
We follow [Conventional Commits](https://www.conventionalcommits.org/):

    type(optional-scope): short description

Types: `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`.

Examples:

    feat: add student bus tracking
    fix(auth): correct login error
    docs: update project documentation

Write in the present tense and keep each commit to one change. Mark breaking changes with `!`, for example `feat!: change route data format`.

## Pull Request guidelines
1. Keep each Pull Request (PR) small and focused on one issue.
2. Use a Conventional Commit style title.
3. Describe what changed, why, and how you tested it.
4. Link the issue, for example `Closes #12`.
5. Add screenshots for interface changes.
6. Update your branch with the latest `main` and resolve conflicts.

## Acceptance requirements
A contribution is accepted only if it:
- solves a stated issue;
- follows the branch and commit rules;
- is tested and does not break existing features;
- updates documentation where needed;
- contains
