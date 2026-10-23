# Setup and build

Source: `contributing-docs/building-and-testing-angular.md`, `adev/README.md`, root `package.json`.

## Prerequisites

- Git. On Windows use Git Bash. PowerShell and cmd are not supported.
- Node.js at the version in `.nvmrc` (`nvm install` then `nvm use`).
- pnpm at the version in the `engines` field of `package.json`. npm and yarn are rejected.
- Windows only: MSYS2 for Bazel.
- Optional: the Dev Container configuration, which has Node and pnpm preinstalled.

## Get the sources

```shell
git clone git@github.com:<username>/angular.git
cd angular
git remote add upstream https://github.com/angular/angular.git
pnpm install
```

Sync before every new branch: `git fetch upstream` then branch from `upstream/main`.

## Build

```shell
pnpm build
```

Output goes to `dist/packages-dist`.

## Run the docs site (angular.dev)

```shell
pnpm adev
```

- Content is Markdown under `adev/src/content`. The first build is slow.
- The script refuses to run on CI.
- If you see `bazel failed: missing input file`, run `pnpm bazel clean`, and if that fails `pnpm bazel clean --expunge`.
- `pnpm adev:build` builds the site once.

## Other runnable things

| Command | Purpose |
| --- | --- |
| `pnpm dev` | Run the dev-app for experimenting (also `dev:prod`, `dev:build`) |
| `pnpm devtools:devserver` | Run Angular DevTools dev server |
| `pnpm devtools:test:unit` | DevTools unit tests |
| `pnpm devtools:build:chrome` | Build the DevTools Chrome extension |

## Try your change in another project

```shell
pnpm ng-dev misc build-and-link <path-to-local-project-root>
```

Then in that project run `ng cache disable`, and invoke the CLI with `node --preserve-symlinks --preserve-symlinks-main node_modules/@angular/cli/lib/init.js serve`.

## Format and lint before committing

```shell
pnpm ng-dev format changed      # format files changed since main
pnpm ng-dev format all
pnpm ng-dev format files <files..>
pnpm lint                       # tslint plus format check
```

CI fails and the PR cannot merge if formatting is wrong.
