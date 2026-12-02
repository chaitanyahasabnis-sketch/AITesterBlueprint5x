# CareerFlow AI — Phase 1: Foundation

## Date
2026-11-30

## Objective
Build the foundation of CareerFlow AI, an AI-assisted job-search workspace, in `Chapter_03.5_JobFit/CareerFlowAI/`. Phase 1 covers:
- the project scaffold and the full database schema
- authentication, onboarding and the app shell
- environment tooling and the test harness (unit, API and E2E)

Every phase ends at a gate where the user tests the work and approves it before it is committed.

## Tools and Technologies Used
- **Framework:** Next.js 16.4.6 (App Router, Cache Components, `proxy.ts`), React 19.3 and TypeScript 6.0 (strict).
- **Data:** Prisma 7.10.1 with the `@prisma/adapter-pg` driver adapter, on Neon Postgres (separate dev and test branches).
- **Auth:** Auth.js v5 (`next-auth@5.0.0-beta.32`) with JWT sessions, Credentials and a conditional Google/GitHub provider.
- **UI:** Tailwind 4, Radix UI, cmdk, TanStack Query, Zustand and Zod 4.
- **Testing:** Vitest 5, Testing Library, Playwright 1.65 and `@axe-core/playwright`.
- **Environment:** Node 26.12 and npm 12.2 on Windows 10, with GitHub Actions for CI.

## Steps Performed
1. **Prerequisite check.** Node, npm and Git were OK; Docker was missing, so the user chose Neon.
2. **Safety rules.** Added PowerShell versions of the Bash deny rules in `.claude/settings.json`.
3. **Git setup.**
   - Created a nested git repo (`git init -b main`) and the `chore: initial setup` commit.
   - Added one line to the parent repo's `.gitignore` so it ignores the nested repo.
   - Wrote DECISIONS.md containing the phase-gate protocol and the build plan.
4. **Scaffold and dependencies.**
   - Scaffolded with `create-next-app@16.4.6` in a scratch folder, then copied it in.
   - Pinned stable versions. The `latest` tag pointed to an 8.0 release candidate, and the lint tooling needs TypeScript below 6.1.
5. **Database.**
   - Wrote the Prisma schema: 40 tables, all scoped to a workspace and versioned.
   - Generated the first migration offline with `prisma migrate diff`, and applied it once the Neon URLs arrived.
6. **Server layers.**
   - Env validator, logger with redaction, AES-GCM crypto, rate limiter, typed errors, and the `route()` wrapper.
   - Workspace-scoped repositories, plus services for account, onboarding, preferences, demo data and quick add.
7. **Auth.** Registration, email verification, lockout, reset, password change, an in-house Auth.js adapter and the JWT revocation check.
8. **UI.** Design tokens, UI primitives, the app shell (sidebar, Ctrl+K palette, quick add), auth pages, onboarding, Today and Settings.
9. **Tests and docs.** Unit, API and E2E tests (including axe and mobile), the seed, CI, and the README.
10. **Fixes from verification and from the user's testing.** Listed under Challenges below.

## Code Examples
Optimistic-concurrency update (a stale version gets 409; another workspace's id gets 404):
```ts
const res = await delegate.updateMany({
  where: { id, workspaceId, version: expectedVersion },
  data: { ...data, version: { increment: 1 } },
});
if (res.count === 0) throw current ? versionConflict({ currentVersion: current.version }) : notFound(entity);
```

Hydration-safe "today" label, formatted with the user's own locale and time zone:
```tsx
const isClient = useIsClient(); // useSyncExternalStore: false during SSR and hydration
const today = isClient ? formatLongDate(new Date(), locale, timeZone)
                       : <span className="inline-block h-5 w-44" aria-hidden="true" />;
```

E2E guard for hydration errors, which Next.js reports through `window.reportError`:
```ts
await page.exposeFunction("__cfReportPageError", (msg: string) => record(msg));
await page.addInitScript(() => window.addEventListener("error", (e) =>
  (window as any).__cfReportPageError?.(e.error?.message || e.message)));
```

## Challenges Faced
- **npm 12 blocked install scripts,** so the Prisma engines and esbuild didn't install.
- **`prisma migrate diff` printed nothing** with no database configured. The schema engine needs a datasource argument even for a diff from empty.
- **Vitest failed on Windows** with "Cannot read properties of undefined (reading 'config')". A lowercase `d:\` working directory made Node load two copies of vitest.
- **Cache Components broke two things:** prerendering made GET API routes throw an internal "bail out" error, and `connection()` threw when tests called route handlers directly.
- **Library incompatibilities:**
  - `@auth/prisma-adapter` is typed against `@prisma/client`, which Prisma 7's new generator no longer populates.
  - `next-auth` couldn't be imported in plain Node tests: it imports `next/server` without a file extension.
- **E2E failures:**
  - Selectors failed because `getByLabel` matched label text that included the hidden required asterisk.
  - Onboarding "Finish" bounced back to onboarding, because `router.replace` raced `router.refresh`.
  - axe reported three problems: two buttons whose accessible name didn't include their visible text, and a success toast below 4.5:1 contrast.
- **Hydration mismatch on Today, reported by the user.** The automated tests didn't catch it, for three reasons:
  1. The test browser used the same locale as the server.
  2. React's production build patches text mismatches silently.
  3. Next.js reports these through `window.reportError`, which Playwright's console and `pageerror` listeners don't capture.

## Solutions Implemented
- **Install scripts:** approved the three packages in `package.json#allowScripts`.
- **Migration diff:** passed a placeholder `DIRECT_URL`; the diff never connects to it.
- **Vitest on Windows:** added `scripts/vitest.mjs`, which re-spawns vitest with an upper-cased drive letter.
- **Cache Components:**
  - `route()` now calls `connection()` and `unstable_rethrow`, so API routes always run at request time.
  - API tests mock `connection()`.
- **Libraries:**
  - Wrote an in-house Auth.js adapter that also creates the workspace atomically.
  - Moved provider flags into a module that doesn't import `next-auth`.
- **E2E fixes:**
  - Selectors use `getByRole` with an exact name.
  - Onboarding uses `router.replace` without a refresh, and the server redirects users who have already onboarded.
  - The accessibility issues and the toast contrast are fixed, and the axe helper now reports each failing element's selector.
- **Hydration:**
  - Formatters now take an explicit locale and zone.
  - Clock-dependent text renders client-only.
  - A `hydration-dev` Playwright project runs `next dev` on :3101 with its own build directory, and every E2E browser uses a locale and time zone different from the server's.
- **Smaller fixes:**
  - `.env.example` placeholders could pass validation, so the validator now rejects them.
  - CSP `upgrade-insecure-requests` is added only for https origins.
  - Postgres `sslmode=require` is pinned to `verify-full`.
  - POSTs that create nothing return 200.

## Key Learnings
- **Read the bundled framework docs.** Next.js 16 ships its docs in `node_modules/next/dist/docs`. They explain Cache Components, `proxy.ts`, and why nonce-based CSP conflicts with partial prerendering.
- **Make test oracles independent of the code under test.** Fixture-derived expectations caught real issues; one example is the deterministic demo dataset's stage mix and date rules.
- **A test that has never failed proves little.** Re-introducing the bug showed that the first two hydration "guards" could not detect it.
- **Formatting differs between environments.** ICU and CLDR versions vary (Node 26's en-GB has no comma after the weekday), so tests should assert meaning rather than punctuation.
- **Windows needs its own care in Node tooling:** drive-letter case, shell quoting, and `npx` behaviour in npm 12.

## Testing and Verification
These are the final results observed on 2026-11-30, after all fixes:

| Check | Result |
|---|---|
| `npm run lint` | 0 problems |
| `npm run typecheck` | 0 errors |
| `npm run format:check` | clean |
| `npm run test:unit` | 9 files, 135/135 passed; domain coverage 98.6% statements, 93.3% branches |
| `npm run test:api` | 24/24 passed against the Neon test branch: success, 400, 401, 409, cross-user isolation, rate limiting |
| `npm run build` | succeeded, 28 routes |
| `npx playwright test` | 19/19 passed: 12 desktop, 5 mobile, 2 hydration-dev |
| Dev database | `prisma migrate dev` applied the init migration; `db:seed` created 60 demo applications; a second run added nothing; `/api/health` returned `ok` |
| Hydration guard proof | with the original bug re-introduced, the production E2E passed and `hydration-dev` failed |

**Not yet verified:** real Google/GitHub sign-in, sending email through Resend, and CI on GitHub (no remote exists yet).

## Future Improvements
- **Phase 2:** Applications board and table, job detail, stage and date rules, duplicate detection, trash and purge, and import/export.
- **Phase 7:**
  - Evaluate an SRI-based CSP in place of `'unsafe-inline'`.
  - Run Lighthouse.
  - Raise unit and API coverage of the server code, which unit tests alone cover at 48%.
- **Stage B:** test OAuth and Resend end to end, and run CI on GitHub.
- Consider showing Neon cold-start latency (about 2.2 s on the first request) in the health check or the UI.
