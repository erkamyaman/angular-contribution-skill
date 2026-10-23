# Commit and PR

Source: `contributing-docs/commit-message-guidelines.md`, `contributing-docs/using-fixup-commits.md`, `.github/PULL_REQUEST_TEMPLATE.md`.

Release notes are generated from commit messages, so the format is enforced.

## Format

```
<type>(<scope>): <short summary>
<BLANK LINE>
<body>
<BLANK LINE>
<footer>
```

## Type

`build`, `ci`, `docs`, `feat`, `fix`, `perf`, `refactor`, `test`.

## Scope

The npm package affected, as the changelog reader would perceive it. Current scopes: `animations`, `benchpress`, `common`, `compiler`, `compiler-cli`, `core`, `dev-infra`, `devtools`, `docs-infra`, `elements`, `forms`, `http`, `language-service`, `language-server`, `localize`, `migrations`, `platform-browser`, `platform-browser-dynamic`, `platform-server`, `router`, `service-worker`, `upgrade`, `vscode-extension`, `zone.js`. Re-check the live guideline for the current list.

Exceptions to "use the package name":

- `docs-infra`: infrastructure of the angular.dev app under `/adev` (application code, tooling, config).
- Editing documentation content such as a `.md` file: use `docs:` with no scope.
- `migrations`: `ng update` migrations.
- `devtools`: the browser extension.
- `dev-infra`: `/scripts` and `/tools`.
- No scope: cross-package `test` or `refactor`, and docs changes not tied to a package.

## Summary

Imperative, present tense ("change", not "changed"). Not capitalized. No period at the end.

## Body

- Mandatory for every type except `docs`. At least 20 characters.
- Imperative, present tense. Explain why the change is made, and optionally compare old and new behavior.

## Footer

- Reference issues: `Fixes #<issue>` or `Closes #<pr>`.
- Breaking change: `BREAKING CHANGE: <summary>`, blank line, description with migration instructions.
- Deprecation: `DEPRECATED: <what>`, blank line, description with the update path.

## Reverts

Start with `revert: ` plus the reverted header. The body says `This reverts commit <SHA>` and why.

## Examples

```
fix(docs-infra): correct the quoted error message
```

```
docs: fix typo in the signals guide
```

## PR title and description

- The PR title follows the same header format.
- Fill every section of `.github/PULL_REQUEST_TEMPLATE.md`: the checklist (commit message, tests added, docs updated), PR type, current behavior with `Issue Number:`, new behavior, breaking change yes or no, other information.
- Add the proof: before and after screenshots for visual changes, the failing and passing test output for code.

## Review feedback

```shell
git commit --all --fixup HEAD
git push
```

Fixup commits are squashed later. To change only the last commit message: check out the branch, `git commit --amend`, then `git push --force-with-lease` (only on your own PR branch, and only when the user asks for a push).
