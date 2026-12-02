# CareerFlow AI — Phase 6: Lite Enterprise (Audit Log, Backup & Restore, Share Links, PWA)

## Date
2026-12-01

## Objective
Add the "lite enterprise" layer to CareerFlow AI (`Chapter_03.5_JobFit/CareerFlowAI/`):
- **Audit log viewer:** append-only, with filters, search, paging and CSV export.
- **Backup & restore:** checksum-verified backups; restores with preview, Merge or Replace, a typed confirmation, an automatic safety backup and an all-or-nothing apply. This is the restore part of scenario 7.
- **Mentor share links:** read-only, logged out, with salary hidden by default; revocable and rate-limited (scenario 14).
- **Installable PWA:** with a read-only offline mode (scenario 12).

## Tools and Technologies Used
- **App stack:** Next.js 16.4.6 (App Router, Cache Components, Partial Prefetching), React 19, TypeScript strict; Prisma 7.10.1 on Neon Postgres.
- **Database:** Postgres triggers (append-only audit log) and advisory locks (one restore at a time per workspace).
- **Service worker:** `serwist` 9.5.15 runtime library, bundled with `esbuild` 0.28.2 in a `prebuild` step.
- **Backups and validation:** jszip for ZIP backups; Zod model mirrors for per-record validation.
- **Testing:** Vitest for unit and API tests against a Neon `test` branch; Playwright with `@axe-core/playwright` for E2E, offline emulation, downloads and accessibility.

## Steps Performed
1. **Schema.** Added a migration with:
   - `ShareLink` (only a token hash is stored)
   - `BackupJob` (history only, never file contents)
   - an `Activity` action index
   - a trigger that rejects any `UPDATE` on `Activity`
2. **Pure domain rules:**
   - `backup-format.ts`: envelope, version, checksum, per-record schema, uniqueness and reference validation, a restore spec for 28 record types, and an id-plan function
   - `share.ts`: expiry, status, token shape and an allowlist redaction
   - `audit.ts`: labels, before → after text and CSV rows
3. **Services and routes:**
   - **Audit:** list and CSV export.
   - **Backup:** download with a recorded `BackupJob`.
   - **Restore:** preview and commit in one transaction under an advisory lock.
   - **Share links:** create, list and revoke, plus a public JSON endpoint and a view beacon.
   - **`/welcome`:** a post-sign-in router.
4. **UI.** Four new settings pages (Audit log, Sharing, Backup & restore, Offline & app), a public share page, an `/offline` page and an offline banner. Every sign-out path clears the offline caches.
5. **PWA:**
   - **Worker:** `src/sw/sw.ts` caches Today, Applications and the board network-first.
   - **Edits offline:** the API client blocks mutations while offline. TanStack Query mutations use `networkMode: "always"` so nothing is queued.
   - **Updates:** a new version waits for the user to click reload.
   - **Icons:** generated with Playwright.
6. **Tests:** 54 unit tests, 15 API tests and 6 E2E tests, plus new accessibility and hydration coverage. Decisions D79–D85 were logged and the README updated. After the user approved, I committed (`8568b56`) and tagged `phase-6-done`.

## Code Examples
Deterministic id planning makes restores idempotent and keeps them isolated from other accounts:

```ts
// 1 same id here → present · 2 derived id here → present (restored before) · 3 natural key → matched
// 4 id unused anywhere → insert as-is · 5 id used by another workspace → insert with derived id
if (inWorkspace.has(oldId)) return { oldId, newId: oldId, action: "present" };
const derived = derive(oldId); // "r" + sha256(workspace:table:oldId).slice(0, 24)
if (inWorkspace.has(derived)) return { oldId, newId: derived, action: "present" };
```

An append-only audit log enforced by the database, not by convention:

```sql
CREATE TRIGGER "activity_no_update" BEFORE UPDATE ON "Activity"
  FOR EACH ROW EXECUTE FUNCTION "activity_block_update"();
```

A view beacon that counts once and lets the page settle:

```ts
void fetch(`/api/public/share/${token}/view`, { method: "POST", credentials: "omit" })
  .then((r) => r.text()) // an unread body keeps the request "loading" → never network-idle
  .catch(() => undefined);
```

## Challenges Faced
- **Serwist on Next 16.** `@serwist/turbopack` 9.5 states it is for apps without `cacheComponents`, and `@serwist/next` needs webpack.
- **Restore collisions:**
  - restoring into a fresh account collided with record ids that the original account still uses
  - fresh accounts already have default stages and example views
  - Replace keeps the audit log, so restored history entries clashed with ones still there
- **Double view count.** Each share-page open counted 2 views. Next 16 ran a runtime prerender pass and then the real render, and the server log flagged `Date.now()` in that prerender.
- **Network never idle.** The share page never reached network-idle in Playwright: the beacon's response body was never read. Removing `keepalive` did not fix it.
- **Soft 404.** With Cache Components, `notFound()` after streaming starts returns HTTP 200 with `noindex`.
- **Hydration check overlap.** It ran beside the developer's dev server: on Windows, `process.kill(pid, 0)` throws `EPERM` for a live process, and the test config read that as "not running".
- **Test database outage.** The Neon test branch's password changed mid-phase. The replacement branch was a schema-only copy with an empty migration history.
- **Instant-validation error.** The user hit a dev-only "Could not validate `instant`" error: a new user's sign-in rendered `/today` and redirected to onboarding mid-render.
- **Smaller issues:**
  - `Response.text()` strips the UTF-8 BOM, which hid the CSV BOM from a test.
  - `.first()` matched hidden copies of text (mobile and desktop layouts both render).
  - Shell heredocs halved backslashes in generated test files.

## Solutions Implemented
- **Service worker:** bundled the worker from Serwist's runtime library with esbuild as `prebuild`, with a per-build version so updates are detected (D80).
- **Restore collisions:**
  - **Ids:** derived ids for any id owned elsewhere.
  - **Merging:** natural keys (stage, tag, company and saved-view names, lineage and version, week start); saved views merge by name without a uniqueness check.
  - **Activity:** an identity check even in Replace mode.
- **Share views:**
  - Moved counting out of server rendering into a one-time browser beacon, and added `connection()` so the share content stays out of the prerender pass.
  - Read the beacon's response body; confirmed with a Playwright probe that listed pending requests.
- **Soft 404:** documented it (D81); the JSON endpoint still returns a real 404.
- **Hydration check:** `EPERM` is now treated as "process exists".
- **Test database:** verified the new branch with `prisma migrate diff` (empty) and a trigger check, then marked the migrations applied with `migrate resolve`. Nothing was dropped, and tests never fall back to the dev database.
- **Sign-in:** added `/welcome`, a route handler that answers with a 303 redirect to onboarding or the destination before any page renders (D85).
- **Test fixes:** check the BOM on raw bytes, use `filter({ visible: true })`, and make file edits with the Edit tool when escaping matters.

## Key Learnings
- **Never trust identifiers from an import.** Re-own every row, regenerate storage keys, and derive ids deterministically. That one rule gives isolation, idempotency and safe merges.
- **Validate everything before the first write, and still wrap the write in one transaction.** One test deliberately passes validation but fails in the database, which proved the Replace wipe rolls back too.
- **Server rendering can run more than once in modern Next.js.** Side effects such as counters belong in explicit requests, not in render.
- **"Network idle" waits are a useful smoke detector.** A hang exposed an unread fetch body that real users would never notice.
- **Offline mode is mostly about saying no clearly.** Block mutations up front, never queue them silently, and clear personal caches on sign-out.
- **When infrastructure changes underneath you, compare before acting.** Checking hosts, the schema diff and row counts showed the new test branch was safe to adopt without dropping anything.

## Testing and Verification
These results were observed on 2026-12-01, in the final run after all fixes:

| Check | Result |
|---|---|
| `npm run lint`, `npm run typecheck` (app + service worker), `format:check` | exit 0, clean |
| Unit tests (Vitest) | 15 files, 314/314 passed |
| Domain coverage (from the run before the final sign-in change) | 94.03% statements, 84.58% branches, 94.47% functions, 96.05% lines |
| API tests against the Neon `test` branch | 8 files, 111/111 passed |
| `npm run build` | succeeded, 127 routes (service worker built first) |
| Playwright E2E | 47/47 passed (13.5 min), desktop and mobile |

- **Hydration:** skipped in the final run because the developer's `next dev` was running; it still needs a separate `npm run test:hydration` run.
- **Earlier unexplained failures:** one earlier full API run had two HTTP 500 errors that did not reproduce in two later full runs, and the cause is unknown. That run logged nothing.
- **Fixed before the final run:** earlier E2E runs had failures, all fixed: hidden-text locators, the double view count, the network-idle hang, the hydration overlap and an onboarding redirect race.
- **Not automated:** the update prompt and the browser's install prompt. Both are covered by manual steps.

## Future Improvements
- **Phase 7:**
  - run hydration with the dev server stopped
  - Lighthouse and PWA installability checks against `next start`
  - a security review of the share link, restore and offline caches
  - a full README with an architecture diagram
- **Phase 8:** client uploads to Vercel Blob for restores over 4.5 MB, and Blob-backed attachments in backups.
- **PWA:** optionally precache the build's static assets, so pages not yet visited still have their JavaScript offline.
- **Share page:** a real 404 status through a lightweight Proxy check, if it becomes a compliance need.
