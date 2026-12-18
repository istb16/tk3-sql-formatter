# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
npm run dev       # Start dev server (localhost:5173)
npm run build     # Production build → dist/
npm run preview   # Serve the dist/ build locally
npm test          # Run Vitest once (jsdom environment)
npm run test:watch  # Run Vitest in watch mode
```

Tests live next to their modules as `src/lib/*.test.js`. CI (`.github/workflows/deploy.yaml`) runs `npm test` before building and deploying to Firebase Hosting. Pull requests run the same test and build in `.github/workflows/ci.yml` (no deploy). There is no lint script.

Requires Node `^22.22.2 || ^24.15.0 || >=26` (see `engines` in `package.json`). `overrides` forces `@tailwindcss/node` onto the same `lightningcss` as Vite to avoid a duplicate native binary; remove it once Tailwind's pinned version catches up.

Dependabot (`.github/dependabot.yml`) opens weekly update PRs for npm packages and GitHub Actions.

## Architecture

Single-page application built with Svelte 5 + TailwindCSS v4. Logic is split across `src/App.svelte` (state, actions, template) and supporting modules in `src/lib/`.

The details are split into path-scoped rules under `.claude/rules/`, loaded when the matching files are touched:

- `formatter.md` — the formatting pipeline (`formatter.js`, `dialect-syntax.js`, `sql-lexer.js`, `line-tree.js`) and template placeholders (`templates.js`). Read it before changing how a line is joined or how a dialect is lexed, whichever file you start from.
- `ui.md` — state management in `App.svelte`, i18n, colors and dark mode, narrow screens, and the dialect list.

`src/tk-base.css` is an unmodified copy of the canonical file in tk3-biz-html (`design/tk3-apps/tk-base.css`). Fix it there and copy it over rather than editing it here, so the tk3 apps stay identical.

