# Coding standards

Source: `contributing-docs/coding-standards.md`. These apply to developing Angular itself, not to apps built with Angular.

- Base style is the Google JavaScript Style Guide plus the TypeScript guidance below. Prettier formats, CI enforces it. Run `pnpm ng-dev format changed` before committing.
- Comments explain why, not what. Use JsDoc for descriptions on classes and members, `//` for explanations. Every `try`/`catch` needs a comment saying which error is caught and why it cannot be prevented.
- Public APIs need user-facing JsDoc. Boolean docs start with "Whether...".
- Avoid boolean arguments that mean "do something extra". Split into separate functions. Use optional arguments only when the API calls for it.
- Avoid `any`. Prefer generics or `unknown`.
- Getters and setters only for `@Input` or API compatibility. Keep them to three lines. Prefer `readonly` properties.
- Prefer `for` and `for of` over `forEach`.
- Prefer `const`, then `let`. Avoid `var`. Use `readonly` wherever possible.
- Naming: write out words, use exact names, `is` and `has` prefixes for booleans (not for `@Input`), no `$` suffix on observables, no `Impl` suffix on classes, no `I` prefix or `Interface` suffix on interfaces, UPPER_SNAKE_CASE for constants and tokens. Name functions for the action they perform.
- Import RxJS `of` as `observableOf`.
- Tests: descriptive jasmine names, descriptive test class names.

Note: Angular's own style wants "why" comments. Follow the project's rule in Angular code even if you keep your own code comment-free.
