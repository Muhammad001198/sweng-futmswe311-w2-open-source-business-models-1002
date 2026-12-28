# Contributing to FUTMinna Campus Transit

FUTMinna Campus Transit (`futminna-campus-transit-oss`) is an open-source campus shuttle tracking API and mobile client that helps students see where their bus is and when it will arrive. The project is at the planning stage, and contributions are welcome.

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
- contains no passwords, API keys or private student data;
- is your own work, or uses material with a compatible license;
- is signed off under the [Developer Certificate of Origin](https://developercertificate.org/) using `git commit -s`, or by adding `Signed-off-by: Your Name <your email>` to the commit message.

## Code review and approval
1. A maintainer aims to respond within 5 working days.
2. At least **one maintainer approval** is required. Authors cannot approve their own PRs.
3. Changes to login, security or student data need **two approvals**.
4. Address all review comments by pushing to the same branch.
5. Once approved and all checks pass, a maintainer merges using **Squash and merge**.

PRs inactive for 30 days may be closed, and can be reopened later.

## Licensing
Contributions are released under the project's license, the GNU AGPL-3.0.
