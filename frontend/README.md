# MarketingAutomationEngine — Frontend

The Angular 22 single-page app for MarketingAutomationEngine. It will be the interface for managing contacts, building automations and inspecting runs, on top of the Laravel API in [`../backend`](../backend).

This file covers working on the frontend. The [root README](../README.md) has the project overview.

## Current status

The frontend is a fresh Angular CLI scaffold. What exists today:

- One root component (`src/app/app.ts`), still showing the Angular CLI placeholder page
- An empty route table (`src/app/app.routes.ts`)
- No connection to the backend: `app.config.ts` doesn't register `provideHttpClient()`, and the dev server has no proxy

The scaffold uses standalone components, signals, SCSS, and zoneless change detection, so there is no `zone.js` dependency.

## Requirements

- Node.js 22.22.3+, 24.15+ or 26+, the versions Angular 22 supports
- npm

The Angular CLI doesn't need to be installed globally. Use the npm scripts below, or `npx ng <command>`.

## Setup and running

```bash
npm install
npm start
```

`npm start` runs `ng serve` and serves the app at <http://localhost:4200>. The page reloads whenever you save a source file.

The backend runs separately (`composer dev` in [`../backend`](../backend)). The app doesn't call it yet.

## Scripts

| Command | Runs | Purpose |
| --- | --- | --- |
| `npm start` | `ng serve` | Dev server at <http://localhost:4200> |
| `npm run build` | `ng build` | Production build into `dist/frontend/browser/` |
| `npm run watch` | `ng build --watch --configuration development` | Development build that rebuilds on change, with no dev server |
| `npm test` | `ng test` | Unit tests in watch mode |
| `npx ng test --watch=false` | | A single test run, for CI |

The production build enforces size budgets. It warns when the initial bundle passes 500 kB and fails above 1 MB. For each component's styles, it warns at 4 kB and fails at 8 kB.

## Testing

Unit tests run on [Vitest](https://vitest.dev/) through Angular's `@angular/build:unit-test` builder, with jsdom as the browser environment. Spec files sit next to the code they test, as `*.spec.ts`.

`src/app/app.spec.ts` checks for the placeholder heading "Hello, MarketingAutomationEngine". Update that test when you replace the placeholder page.

## Code style

[Prettier](https://prettier.io/) is configured in `.prettierrc`: 100-character lines, single quotes, and the Angular parser for HTML templates. There is no npm script for it yet:

```bash
npx prettier --write src    # format
npx prettier --check src    # verify only
```

`.editorconfig` sets two-space indentation and UTF-8. No linter is configured, so `ng lint` won't work until ESLint is added.

## Project layout

```text
src/
├── main.ts              # bootstraps the app
├── index.html
├── styles.scss          # global styles
└── app/
    ├── app.ts           # root component (with app.html, app.scss)
    ├── app.config.ts    # application-wide providers
    └── app.routes.ts    # route table
public/                  # static assets, copied into the build as-is
```

Generate new code with the CLI. Components default to SCSS:

```bash
npx ng generate component contacts/contact-list
```

## AI-assisted development

`.claude/CLAUDE.md` holds the Angular conventions agents follow in this folder:

- Standalone components, with `input()` and `output()` instead of decorators
- Signals and `computed()` for state
- Native control flow (`@if`, `@for`)
- `inject()` instead of constructor injection
- Signal Forms for new forms
- Lazy-loaded feature routes
- WCAG AA accessibility

## License

MIT
