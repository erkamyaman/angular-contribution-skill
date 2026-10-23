# Docs authoring (angular.dev)

Source: `contributing-docs/documentation-authoring.md`, `adev/README.md`.

Content lives in Markdown under `adev/src/content`. For a simple edit you can edit on GitHub. For anything visual or structural, run `pnpm adev` and check the rendered page.

## Audience and tone

- The reader has built at least one web project. Orient content around developer intents.
- Simple, casual, technically precise language. No long preambles. Let code examples speak.
- Prefer framework-agnostic terms (DOM, HTML) when accurate.

## Content types

- In-depth guides: comprehensive, jump-in reading, no step-by-step instructions.
- Tutorials: task-based, step-by-step. Do not mix the two.

## Pitfalls to avoid

| Pitfall | Do this instead |
| --- | --- |
| First person ("we") | Second person or imperative ("Use...") |
| Past or future tense | Present tense |
| Passive voice | Active voice |
| Mixed content types | Keep guides explanatory and tutorials procedural |
| Topic scope creep | One subject per topic, link to MDN for web platform behavior |
| Nested treatments | Never nest callouts, alerts, pills, or put them in table cells |
| Lists with several fields per item | Use a table |
| Non-descriptive links ("here") | Link text describes the target |
| Time-relative statements ("new", "recent", "upcoming") | Describe the framework as it is now |

## Code in docs

- Follow the coding standards naming.
- Use realistic names (`UserProfile`, `CustomSlider`), not `Comp` or `Hello world`.
- Prefer "error" over "exception".
- Examples must be accessible: labels on buttons and controls, alt text on content images, ARIA on custom controls, WCAG contrast.

## Treatments

Callouts, alerts, cards and pills exist. Use callouts for brief asides, alerts sparingly, pills for related links at the end of a section. Never place callouts or alerts next to each other or inside cards.

## Commit type

Changing doc content is `docs:` with no scope. Changing the angular.dev app code is `fix(docs-infra): ...` or `feat(docs-infra): ...`.

Before writing a large doc change, read the live `documentation-authoring.md`, and open an issue first if it is a new topic.
