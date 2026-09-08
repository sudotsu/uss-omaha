# Admin Portal Guidelines

## Scope & Architecture

This directory implements the routes served at `/admin`:

- `page.tsx` renders the passcode login.
- `dashboard/page.tsx` loads published content for the editor.
- `renamer/page.tsx` exposes the local image-renaming utility.
- `actions.ts` contains authenticated server actions for reading, publishing, restoring, and inspecting `content.yml` revisions.
- `logout-action.ts` terminates the admin session.

Most interactive UI lives in `src/components/admin`. Authentication is centralized in `src/lib/auth.ts`, route protection in `src/proxy.ts`, content validation in `src/lib/content-schema.ts`, and conflict handling in `src/lib/content-merge.ts`. Keep these responsibilities separate when extending the portal.

## Security Rules

Treat every server action as an authorization boundary. Call `requireSession()` before reads or mutations that expose repository data, deployment state, media, or revision history. Never return secrets to client components or log credentials. Preserve secure, HTTP-only session cookies and the login rate-limit behavior.

The portal requires `ADMIN_JWT_SECRET` and `ADMIN_PASSCODE`. GitHub-backed publishing additionally requires `GITHUB_TOKEN`, `REPO_OWNER`, and `REPO_NAME`. Do not hard-code or commit these values.

## Content Publishing

Validate all proposed content with the shared schema before writing. Preserve the expected-SHA check: concurrent edits must be merged or surfaced, never silently overwritten. Publishing targets `content.yml` on `main` and should revalidate both `/` and `/print`. Restores must create a new commit rather than rewriting Git history. Keep local filesystem writes restricted to development mode.

## Server & Client Components

Default route files and data access to Server Components or server actions. Add `'use client'` only where browser state, events, or APIs are required. Keep Octokit, filesystem access, environment variables, and authentication logic server-only. Maintain serializable action inputs and return explicit success/failure states suitable for user-facing messages.

## UX & Verification

Admin changes must remain usable on narrow mobile screens and support keyboard interaction, visible focus states, clear validation messages, unsaved-change protection, and explicit confirmation for destructive-looking operations. Avoid exposing raw implementation errors to users.

Run `npm run lint`, `npm run typecheck`, `npm test`, and `npm run build`. Add `src/lib/*.test.ts` regression coverage when changing authentication, validation, or merge behavior. For UI work, manually verify login, editing, publishing, stale-content recovery, logout, and the `/print` result.
