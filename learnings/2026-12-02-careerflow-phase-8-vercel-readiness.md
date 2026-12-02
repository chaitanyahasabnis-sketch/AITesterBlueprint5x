# CareerFlow AI — Phase 8: Production Readiness for Vercel

## Date
2026-12-02

## Objective
Prepare CareerFlow AI (`Chapter_03.5_JobFit/CareerFlowAI/`) to run on Vercel's free Hobby plan, before the first push:
- **Fix the two blockers** found in the readiness check: files were stored only on local disk, and uploads could exceed Vercel's 4.5 MB request limit.
- **Production config:** cron schedules, region, migrations during the build, Node version, AI time limits.
- **Access model chosen by the user ("b + c"):** a no-sign-up guest demo, plus open registration through Google.
- **Public `/privacy` and `/terms` pages,** which Google's OAuth consent screen links to.

## Tools and Technologies Used
- **App stack:** Next.js 16.4.6 (Cache Components), Auth.js credentials and Google providers, Prisma 7 on Neon Postgres, TypeScript strict.
- **Storage:** `@vercel/blob` 2.9.0, with a private store (`put`/`get`/`head`/`del`, `access: "private"`).
- **Testing:** Vitest (unit, and API against the Neon test branch), Playwright with axe-core.
- **Vercel config:** `vercel.json` (crons and region), the route segment `maxDuration` export.

## Steps Performed
1. **Checked the real SDK API** in the installed type definitions before writing the Blob adapter: private stores need `access: "private"` on both `put` and `get`, and `get` returns a stream or `null`.
2. **Storage adapter:** Blob when `BLOB_READ_WRITE_TOKEN` is set, local `./uploads` otherwise. Missing blobs throw like missing local files, so existing callers needed no changes.
3. **Upload limits:** one shared module (`src/lib/upload-limits.ts`) gives `min(app limit, platform limit)`. `next.config.ts` builds the platform limit in at build time only when `VERCEL=1`. The browser pre-checks size, and the server enforces the same limit.
4. **Build:** `scripts/build.mjs` runs `prisma migrate deploy` only when `VERCEL_ENV=production`. It refuses to run if the database variables are missing, then runs `next build`.
5. **Vercel settings in code:** `vercel.json` with three daily crons (Hobby's maximum frequency) and region `bom1`. `engines.node` is `26.x`. `maxDuration = 120` on the seven AI routes.
6. **Guest demo:**
   - **Database:** a `User.guestExpiresAt` column (new migration).
   - **Sign-in:** an Auth.js credentials provider `guest` that creates an onboarded workspace filled with the demo dataset.
   - **Access:** an `isGuest` flag in the access context; a `guests: false` route option (403 `GUEST_RESTRICTED`) on 10 routes; Local Rules forced for guests in the AI registry; no email for `@guest.invalid` addresses.
   - **Expiry:** the expiry check sits in both the access layer and the JWT re-check, and the existing daily purge cron also deletes expired guests.
   - **UI:** a "Try the demo" button and an in-app banner.
7. **Sign-up allowlist:** `PASSWORD_SIGNUP_EMAILS` makes password sign-up invite-only. The check runs before any account lookup.
8. **Legal pages:** plain-language `/privacy` and `/terms` describing what the app actually does.
9. **Console email off on Vercel,** so sign-in links can never land in platform logs.
10. **Docs:** `docs/DEPLOYMENT.md`, decisions D93–D100, and updates to the README, USER_GUIDE, TESTING and SECURITY documents.
11. **Verification:** full test suites plus an emulated Vercel production build. After the user's approval: committed `4006712` and tagged `phase-8-done`.

## Code Examples
A route opts out of guest access with one option, enforced by the shared wrapper:

```ts
export const POST = route(
  { body: shareLinkCreateSchema, rateLimit: "mutation", guests: false, name: "share.create" },
  async ({ ctx, body, meta }) => createShareLink(ctx, body, meta),
);
// in route(): if (options.guests === false && ctx?.isGuest) throw guestRestricted();
```

A test pins the exact list, so a restriction can't be added or dropped silently:

```ts
for (const mod of Object.values(modules))
  for (const [method, fn] of Object.entries(mod))
    if (fn?.routeMeta?.guests === false) restricted.push(`${fn.routeMeta.name} ${method}`);
expect(restricted.sort()).toEqual(EXPECTED.sort());
```

Migrations run only in production builds:

```js
if (process.env.VERCEL_ENV === "production") run("npx", ["prisma", "migrate", "deploy"]);
run("npx", ["next", "build"]);
```

## Challenges Faced
- **No email domain:** the user had none, and Resend's test sender delivers only to the account owner, so open password registration would strand new users.
- **Platform request limit:** Vercel rejects request bodies over 4.5 MB before the app runs, with a non-JSON error the UI couldn't explain.
- **A sweep test failed to load** because `import.meta.glob` over all API routes also pulled in the Auth.js route, which can't load under Vitest.
- **A cron test saw nothing to delete:** creating a second guest already purged expired guests inline, so the cron reported 0. The test order was wrong, not the code.
- **An accessibility E2E test timed out twice.** Profiling the Playwright trace showed 97 of 191 seconds spent opening helper pages. A bare Chromium probe measured about 3.2 s per new page on this machine, unrelated to the app.
- **The emulated Vercel build stopped at the database guard,** because `.env.local` isn't in the script's environment locally.
- **The browser hydration project was skipped:** the user's own dev server was running in the same folder.

## Solutions Implemented
- **Sign-up:** Google sign-up is open to everyone, and `PASSWORD_SIGNUP_EMAILS` restricts password sign-up. The guest demo covers visitors who just want a look.
- **Upload limit:** capped at 4 MB on Vercel, with a clear message in the browser and on the server. Recorded as finding F6 with a possible future fix (direct uploads from the browser to Blob).
- **Sweep test:** excluded `/src/app/api/auth/**` from the glob, as the other sweep tests already do.
- **Cron test:** reordered so the expired guest is created last, with a comment explaining why.
- **Accessibility test:** raised its time limit to 300 s, with a comment citing the measurement. It then passed with no violations.
- **Emulated build:** loaded `.env.local` into a subshell for the emulation only. Migrate-then-build ran end to end, and the 4 MB limit was found in the browser bundle.

## Key Learnings
- **Read the installed SDK's type definitions** before using a fast-moving SDK. Private Blob access changed how reads work compared with older public-URL examples.
- **A "demo mode" is safest as a real account with server-enforced limits,** not a UI toggle. The existing workspace isolation then protects guests from each other at no extra cost.
- **Keep the security-relevant list in one place and pin it with a test** (`guests: false` + sweep). Reviewers then see every change to it.
- **Build-time environment flags** (`NEXT_PUBLIC_*` via `next.config` `env`) keep server and browser limits identical, and avoid hydration differences.
- **Profile before changing timeouts.** The trace showed the slowness was machine-wide page creation, not the app, so raising the budget was justified and documented.

## Testing and Verification
These results were observed on 2026-12-02:

| Check | Result |
|---|---|
| Lint, typecheck (app + service worker), Prettier | Clean |
| Unit (Vitest) | 19 files, 347/347 passed |
| API (Vitest, Neon test branch) | Full run: 12 files, 323/323 passed. The guest file, rerun alone after one more test was added: 26/26 |
| Playwright E2E, full run | 51 passed, 1 failed (an accessibility test timed out) |
| That accessibility test, after raising its time limit | Passed alone (5.7 min including the build), no violations |
| Hydration dev project | **Not run:** skipped because the user's dev server was running |
| Emulated Vercel production build | Succeeded: migrations ran (none pending), compiled, `/privacy` and `/terms` static |
| Migration | Applied to the dev and test databases; `migrate diff` against the schema was empty |

- **Not yet tested live (Vercel only):** real Blob storage, real Google sign-in, Vercel cron and the 4.5 MB platform limit. These are scheduled for the live verification after the push.
- **Coverage:** not re-measured in this phase.

## Future Improvements
- **Push and deploy** (needs separate explicit approval), then the live checklist (Phases 9–10).
- **Run the hydration project** with the dev server stopped.
- **Direct browser-to-Blob uploads** to lift the 4 MB limit.
- **A verified email domain in Resend,** so password registration can be opened to everyone.
- **A contact address** on the privacy page once one exists.
