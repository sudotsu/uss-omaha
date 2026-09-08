# Repository Guidelines

## Project Structure & Module Organization

This is a Next.js 16 App Router project using React 19 and strict TypeScript. Routes live in `src/app/`; the main site is `src/app/page.tsx`, with separate `/admin` and `/print` routes. Page-level sections are in `src/components/sections`, reusable primitives in `src/components/ui`, and admin components in `src/components/admin`. Content loading, validation, authentication, and merge logic belong in `src/lib`; shared types belong in `src/types`.

Treat `content.yml` as the source of truth for editable site content. Static images, downloadable PDFs, and forms live under `public/`. Utility and PDF-generation code lives in `scripts/`; `examples/` contains reference material and is excluded from TypeScript and ESLint checks.

## Build, Test, and Development Commands

Use Node 24 (`nvm use`) and install the locked dependency set with `npm ci`.

- `npm run dev` starts the local site at `http://localhost:3000`.
- `npm run lint` applies the Next.js core-web-vitals ESLint rules.
- `npm run typecheck` runs TypeScript without emitting files.
- `npm test` runs the colocated library tests.
- `npm run build` creates a production build; `npm start` serves it.
- `npm run export:pdf` generates the memorial PDF through `scripts/export_pdf.py`.

Before opening a pull request, run `npm run lint && npm run typecheck && npm test && npm run build`, matching CI.

## Coding Style & Naming Conventions

Follow existing TypeScript: two-space indentation, single quotes, no semicolons, and trailing commas in multiline structures. Use PascalCase for React components (`CountdownTimer.tsx`), camelCase for functions and values, and lowercase route directory names. Prefer the `@/` import alias over long relative paths. Keep components focused and validate changes to `content.yml` through the shared Zod schema.

## Testing Guidelines

Tests use Node's built-in `node:test` runner with strict assertions, executed through `tsx`. Name files `*.test.ts` and colocate them with the module under `src/lib`. Add focused regression tests for schema, merge, authentication, or other non-visual behavior. No coverage threshold is enforced, but every bug fix should exercise its failure case.

## Commit & Pull Request Guidelines

History favors short, imperative subjects, sometimes with Conventional Commit prefixes such as `feat:`, `fix:`, or `docs:`. Keep commits narrowly scoped. Pull requests should explain user-visible impact, list verification performed, link related issues when applicable, and include screenshots for UI or content-layout changes.

## Security & Configuration

Never commit secrets. Admin access requires `ADMIN_JWT_SECRET` and `ADMIN_PASSCODE`; publishing also uses `GITHUB_TOKEN`, `REPO_OWNER`, and `REPO_NAME`. Store them in local or deployment environment settings.
