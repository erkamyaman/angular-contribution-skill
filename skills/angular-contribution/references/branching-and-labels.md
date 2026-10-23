# Branching and target labels

Source: `contributing-docs/branches-and-versioning.md`.

## Branches

- `main` is the latest pre-release code.
- `\d+\.\d+\.x` branches (for example `21.2.x`) carry patch releases. The one matching npm `latest` is the active patch branch.
- Always target PRs at `main`. Maintainers merge to the right branches using labels.

## Target labels

Every PR needs exactly one `target:` label. Maintainers normally apply it.

| Label | Meaning |
| --- | --- |
| `target: major` | Breaking change. Only mergeable when `main` is the next major. |
| `target: minor` | New backwards-compatible feature. |
| `target: patch` | Backwards-compatible bug fix. Lands in `main`, the active patch branch and any active RC branch. |
| `target: rc` | Must be in the active release candidate. |
| `target: lts` | Critical security or browser compatibility fix for LTS. |
| `target: feature` | Change to a feature branch. |
| `target: automation` | Only for the angular-robot account. |

## Consequences for contributors

- A `feat` cannot ship in a patch release. A fix that is really a feature waits for a minor.
- Bug fixes and docs fixes are the fastest to land.
- Breaking changes need a `BREAKING CHANGE:` footer and wait for a major.
