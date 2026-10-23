# Contribution rules

Source: `CONTRIBUTING.md`.

## Before you start

- Sign the Contributor License Agreement once. Angular cannot accept code without it. Author every commit with the email address tied to the CLA signature.
- Follow the Code of Conduct.
- Support questions go to Stack Overflow (tag `angular`) or the community Discord, not to issues.

## Issues

- Search the tracker first.
- Bugs need a minimal reproduction. Issues without one get closed.
- Use the issue templates.

## Contribution quality bar for PRs

1. Search open and closed PRs so you do not duplicate work.
2. An issue or the PR itself must clearly describe the problem. Issues require a minimal reproduction.
3. Do design work in an issue, not in the PR. When in doubt, open an issue first.
4. Ideally the PR is tied to an issue, but that is not required.
5. The change should improve code quality (for example addressing a TODO) or improve a feature.
6. Micro optimizations are accepted only with an actual benchmark.
7. Do not open PRs for feature requests not labeled `help wanted`.
8. The change should be well tested.

Adding a new docs topic or substantially rewriting one counts as a major feature, so open an issue first.

## Submitting

1. Fork `angular/angular`, clone your fork, add `upstream`.
2. Branch from `main`: `git checkout -b my-fix-branch main`.
3. Write the patch with tests, following the coding standards.
4. Run the tests and formatting (see testing.md and setup-and-build.md).
5. Commit with the commit message format.
6. Push the branch to your fork.
7. Open a PR against `angular:main`. AGENTS.md says to use the `gh` CLI for PRs.

## Review

- A real person reviews every PR, so expect days, not hours.
- Address feedback with fixup commits and push. See commit-and-pr.md.
- Behavior that goes against the Code of Conduct can get PRs declined.
