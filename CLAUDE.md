# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

Rising Moon: a full-stack app for hosting Fate RPG (Fate Core / Fate Condensed / Fate Accelerated) tabletop character sheets. Portfolio project, MIT-licensed code, Fate SRD content used under CC BY 3.0 (see README.md for the full attribution/license text — do not remove it).

**Current state: boilerplate + Supabase client plumbing + registration + login + logout + password reset/change + sitewide header/footer + character sheet template schema.** The Next.js app, monorepo layout, tooling (Prettier, ESLint, Vitest, Playwright), and a local Supabase dev stack (`supabase/`, see below) are in place. `apps/web/src/lib/supabase/client.ts` and `server.ts` (browser/server client factories) and `apps/web/src/proxy.ts` (session-cookie refresh, route guarding, and forwarding the verified user's id/email to Server Components via headers — stripping any inbound copy of those headers first, since a client must never be able to forge them) wire the app up to that local stack — see `/supabase-smoke-test` for a live sanity check. A `profiles` table with RLS (#4) exists, with a case-folded unique index on `display_name` and an `is_display_name_available` RPC. `/register` (#6) and `/login` (#7) are implemented, with an email confirmation callback route (#30) completing the signup flow, so a full register → confirm → log in path works end to end, landing on `/dashboard` (#5) — a protected placeholder page and the route guard's target. Logout (#8) is reachable from an account dropdown (#55) behind the header's display-name trigger, alongside "Manage account". Password reset (#9) is `/reset-password` (request) → emailed link → `/reset-password/confirm` (set new password); the confirm route only accepts a session that actually arrived via that email — `apps/web/src/lib/recovery-marker.ts` mints a short-lived signed cookie (`RECOVERY_MARKER_SECRET` env var) when `/auth/confirm` verifies a `type=recovery` link, and the proxy checks it, redirecting any other authenticated visitor to `/account/password` (#51) instead — an in-app change-password form that re-verifies the current password (GoTrue's `secure_password_change` is on in `supabase/config.toml` to enforce that server-side too, not just client-side). `/account` (#54) is a minimal protected landing page linking to `/account/password`, now reachable via the header dropdown's "Manage account" item (#55). A sitewide header (#26) and footer (#43) render on every page via the root layout; the header shows a `/login` link when logged out, or, when logged in, the user's display name (falling back to "Account" if it's null) as an accessible dropdown trigger (`apps/web/src/components/use-dropdown-menu.ts` is the generic open/close/Escape/outside-click/focus-out hook behind it) offering "Manage account" and "Log out" — the footer links to `/license` (the Fate SRD/MIT attribution text). A `character_sheet_templates` table with RLS (#68) now exists — the first app-specific business-logic schema: owner-scoped templates with a `definition jsonb` column (deliberately unvalidated at the DB layer — structural-shape validation is deferred to the application layer, not yet built), a per-owner case-folded unique index on `name` (unlike `profiles`' globally-unique `display_name`), and an `is_default` flag that, once a row is seeded with it `true`, can never be updated or deleted by anyone but `service_role` (`postgres` is also exempt, solely so the `ON DELETE CASCADE` from a deleted `auth.users` row isn't blocked — not reachable through the Data API) — enforced by both the insert/update RLS policies and a dedicated trigger, as groundwork for #76's system-default templates. `@rising-moon/shared-types` exports a matching `CharacterSheetTemplate` type, consumed via a row-mapper at `apps/web/src/lib/character-sheet-templates.ts`. No template-facing UI exists yet (create/list/view/edit are #69-#72); don't assume one does. Still no campaign schema.

## Commands

All commands run from the repo root using npm workspaces (`--workspace=web` targets `apps/web`).

```bash
npm install                          # install all workspaces

npm run dev                          # next dev (apps/web)
npm run build                        # next build (apps/web)
npm run lint --workspace=web         # eslint

npm run format                       # prettier --write, repo-wide
npm run format:check                 # prettier --check, repo-wide

npm run test --workspace=web         # vitest run (unit/component)
npm run test:watch --workspace=web   # vitest, watch mode
npm run test:e2e --workspace=web     # playwright test (requires `npx playwright install` first)
npm run test:db                      # pgTAP (RLS/triggers/grants) against the local Supabase stack
```

### Local Supabase

Requires Docker running locally. The Supabase CLI is a root devDependency (`supabase` package), so `npm run supabase:*` scripts resolve it from `node_modules/.bin` — no global install needed.

```bash
npm run supabase:start   # boots the local stack (Postgres, GoTrue, Realtime, Studio) via Docker
npm run supabase:stop    # tears it down
npm run supabase:reset   # drops and recreates the local DB, replaying supabase/migrations/ and supabase/seed.sql
```

`supabase start` prints the local API URL, anon key, service role key, and Studio URL — copy `apps/web/.env.local.example` to `apps/web/.env.local` and fill those in. Migrations live in `supabase/migrations/`; auth config (password policy, etc.) is in `supabase/config.toml`.

### Database behavior tests

RLS policies, triggers, and Data API grants are verified with [pgTAP](https://pgtap.org/), not just manually against the live stack — a missing `service_role` grant once passed manual review and only surfaced there. Tests live in `supabase/tests/`, one file per concern, with a two-digit numeric prefix controlling run order (`supabase test db` runs all `supabase/tests/*.sql` via `pg_prove` in filename order): `00-helpers.sql` always runs first and sets up shared fixtures; later files aren't required to map one-to-one with migration files — group by table/concern instead, as `01-profiles-rls.sql` / `02-profiles-triggers.sql` / `03-profiles-grants.sql` / `04-profiles-display-name.sql` do for the two `profiles` migrations.

`00-helpers.sql` defines a `tests` schema with role-impersonation fixtures, used like this:

```sql
select tests.create_supabase_user('someone@example.com', jsonb_build_object('display_name', 'Someone')) as user_id \gset
select tests.authenticate_as('someone@example.com');       -- SET LOCAL ROLE authenticated, with a JWT sub claim so auth.uid() resolves
select tests.authenticate_as_anon();                        -- SET LOCAL ROLE anon, no claims
select tests.authenticate_as_service_role();                -- SET LOCAL ROLE service_role
```

`tests.create_supabase_user()` inserts a minimal-but-realistic row into `auth.users` and returns its id. That insert fires `on_auth_user_created`, so the seeded user already has a `public.profiles` row via `handle_new_user()` — don't also insert one yourself. Every test file but `00-helpers.sql` wraps its body in `BEGIN; ... ROLLBACK;` so seeded users and any mutations don't leak between files or across reruns; `00-helpers.sql` is deliberately unwrapped so its schema/functions/grants commit and are available to every later file in the same run.

Running locally requires Docker (`npm run supabase:start` first), then:

```bash
npm run test:db
```

Unlike CI (where a fresh runner's `supabase start` always boots an empty, freshly-migrated container), `supabase test db` does not reset the database itself — it runs against whatever the local stack currently has. If your local stack has drifted from a clean migrated state, run `npm run supabase:reset` first.

Adding coverage for a new migration: add a new numbered file (or a few, grouped by concern) reusing the `tests.*` helpers above; follow the pattern in the existing `profiles` files for role-impersonation and RLS/grant assertions. Keep DB-invariant assertions (policies, triggers, grants) here — user-visible flow coverage (e.g. register → confirm → profile appears) belongs in Playwright, not duplicated in pgTAP.

Run a single test:

```bash
npm run test --workspace=web -- src/app/page.test.tsx   # one Vitest file
npm run test --workspace=web -- -t "renders the home"   # by test name
npx playwright test e2e/home.spec.ts                     # one Playwright file (from apps/web)
```

## Development workflow

For each work item (a GitHub issue, a bug, etc.), follow this sequence:

1. Check out a new branch for the work item off `master` (naming convention: `feature/<slug>-issue-<n>` or `fix/<slug>-issue-<n>`, matching existing branch history).
2. Draft a plan — noting whether the change affects this file's "Current state" paragraph or any other part of CLAUDE.md, even if the answer is "no changes needed" — and get it approved before writing code. Planning stays in the main session (it's a conversation with the user, and the main session needs the plan's context to judge later phases), but for broad codebase searches while planning, use the built-in `Explore` agent rather than reading files directly. The main session then orchestrates the rest through the project subagents in `.claude/agents/`, so each phase runs in a fresh context and no manual `/clear` is needed. Every approval gate stays in the main session: subagents can't pause for approval, so each one does its phase, reports back, and the main session presents the result and waits for the user.
   a. **Tests (`test-writer` agent):** pass it the approved plan. It writes failing tests only (TDD red) and reports them. Present the tests for approval; for revisions, continue the same agent via SendMessage.
   b. **Implementation (`implementer` agent):** pass it the approved plan and the approved test files. It implements until the full suite, lint, and format checks pass, without editing the approved tests. Present the change for approval.
   c. **Review:** run `/code-review` from the main session and present the findings. Route any approved fixes back to the `implementer` agent.
   d. **Commits (`commit-organizer` agent):** have it propose a commit structure and present that for approval. Once approved, continue the same agent via SendMessage to create the commits (pass it the commit attribution trailer).
3. Commit structure rule (enforced by `commit-organizer`): keep each commit's tests together with the source changes they test — never split a change from its own test coverage across commits.
4. Before opening a pull request (e.g. via `gh pr create`), audit CLAUDE.md against the diff being introduced — and, where practical, against the current state of the codebase generally. If CLAUDE.md is stale or inaccurate relative to the change, stop and tell the user the specific updates needed instead of opening the PR; proceed only once CLAUDE.md is updated or the user explicitly says to open the PR without updating it.

## Architecture

**Monorepo via npm workspaces** (`workspaces: ["apps/*", "packages/*"]` in the root `package.json`):

- `apps/web` — the Next.js 16 App Router app (TypeScript, Tailwind CSS). Currently the only app.
- `packages/shared-types` — `@rising-moon/shared-types`, a package for types shared across apps. Currently exports `CharacterSheetTemplate` (the `character_sheet_templates` row shape, camelCased). It's wired into `apps/web` as a workspace dependency and listed in `next.config.ts`'s `transpilePackages`, so future shared types (e.g. a chat/roll-message shape) can be dropped into it and consumed from `apps/web` without extra config.

Tooling is split root vs. per-app: Prettier and `eslint-config-prettier` live at the repo root and apply across the whole monorepo (single shared `.prettierrc`); ESLint itself, Vitest, and Playwright are configured per-app in `apps/web` since it's currently the only lintable/testable workspace.

**Testing setup** (`apps/web`):

- Vitest (`vitest.config.mts`) runs in `jsdom`, with Vite's native `resolve.tsconfigPaths` option resolving the `@/*` alias and `vitest.setup.ts` loading `@testing-library/jest-dom/vitest` matchers. Vitest does not support `async` Server Components (a Next.js limitation) — use Playwright for anything async-Server-Component-shaped.
- Playwright (`playwright.config.ts`) builds and starts the app in production mode (`npm run build && npm run start`) rather than using the dev server, per Next.js's own recommendation for e2e.

**Next.js 16 gotcha**: this app runs Next 16, where `middleware.ts` was renamed to `proxy.ts` (exported function `proxy`, not `middleware`) — relevant the moment auth/session or request-interception logic gets added. The installed Next package ships its own version-specific docs at `node_modules/next/dist/docs/` (hoisted to the workspace root, not `apps/web/node_modules`) — check there before assuming an App Router convention matches older Next.js knowledge.
