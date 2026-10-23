# Testing

Source: `AGENTS.md`, `contributing-docs/building-with-bazel.md`, `contributing-docs/building-and-testing-angular.md`, `contributing-docs/public-api-surface.md`, `contributing-docs/debugging-tips.md`.

Bazel is the primary build and test tool. Always go through pnpm: `pnpm test` is `bazelisk test`, and AGENTS.md also names `pnpm bazel test //target`.

## Run tests

```shell
pnpm test //packages/core/test:test            # one suite, in node
pnpm test //packages/core/test:test_web        # one suite, in karma
pnpm test //packages/core/...                  # every test in one package
pnpm test //packages/...                       # all packages (the full pre-PR run)
```

- The `...` is a Bazel wildcard, not a placeholder to substitute.
- The first build of a target is slow. Later runs are cached.
- `ibazel` runs a target in watch mode.
- Run the tests for the area you changed. CI runs the affected tests too, but the docs ask for the full `//packages/...` run before a PR when feasible.

## Useful flags

- `--config=debug`: launch in debug mode.
- `--test_arg=--node_options=--inspect=9228`: change the inspector port.
- `--test_tag_filters=<tag>`: run only tests with that tag.

If unrelated tests fail, check that you used the proper flags.

## Other checks CI runs

| Command | Purpose |
| --- | --- |
| `pnpm lint` | tslint and format check |
| `pnpm public-api:check` / `pnpm public-api:update` | Public API golden files |
| `pnpm symbol-extractor:check` / `:update` | Tree-shaking symbol goldens |
| `pnpm ts-circular-deps:check` | Circular dependency check |

If you change a public API, accept the new golden file with `pnpm public-api:update` and include it in the PR.

## Writing tests (from AGENTS.md)

- Create standalone components and directives. Do not introduce new NgModules or non-standalone components, even if sibling tests use them.
- Prefer current best practices over the existing style in the same file.
- Test components usually need no selector unless used in a template.
- Components are `OnPush` by default. Prefer signals for test component state.
- Assume zoneless. Do not call `fixture.detectChanges()` to trigger updates. Use Act, Wait, Assert: change state, `await fixture.whenStable()`, then assert.
- Keep tests fast: use `useAutoTick()` from `packages/private/testing/src/utils.ts` to fast-forward the mock clock.
- When waiting is needed, use async tests with `await timeout(ms)`, `await fixture.whenStable()`, or the `waitFor` helper from `@angular/private/testing`.
- Name tests as sentences ("should not reuse routes upon location change") and give test classes descriptive names.

## Debugging

- Node test in Chrome DevTools: open `chrome://inspect`, run `pnpm bazel test <target> --config=debug`, attach.
- Node test in VS Code: add an Attach to Process config on port 9229, then run the target with `--config=debug`.
- More in `contributing-docs/debugging-tips.md`.
