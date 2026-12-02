# CareerFlow AI — Phases 9–10: Deployment to Vercel and Live Verification

## Date
2026-12-02

## Objective
Put the Phase 8 build of CareerFlow AI (`Chapter_03.5_JobFit/CareerFlowAI/`) live on Vercel and prove it works there:
- **Deploy:** push to a private GitHub repo and let Vercel build and deploy, including the first database migrations.
- **Verify live:** check the site against the real services (Neon, Google, Resend, Vercel Blob, Vercel Cron).
- **Release:** tag `v1.0.0`.

## Tools and Technologies Used
- **Git and GitHub:** a private repo; the push triggers Vercel's Git integration.
- **Vercel (Hobby):** build, Functions in `bom1`, Cron Jobs, a private Blob store.
- **Services:** Neon PostgreSQL (production project), Resend (test sender), Upstash Redis, Google OAuth.
- **Checks:** `curl` (health, headers, status codes); Playwright with `BASE_URL` for a live smoke run; axe-core.

## Steps Performed
1. **Pushed** after the user's explicit "push": added `origin`, pushed `main` and the tags `phase-1-done` through `phase-8-done`.
2. **Watched for the deploy** by polling `/api/health` every 10 s. It answered after about 190 s with `status: ok, db: ok`, which shows the production build ran `prisma migrate deploy` against the empty Neon database.
3. **Read-only smoke checks with `curl`:**
   - public pages, the manifest and the service worker → 200
   - signed-out API → 401; cron without the secret → 401
   - `/api-docs` → 404 (development only)
   - security headers present
   - `/api/auth/providers` → `credentials, guest, google`
   - register page → shows the invite-only note
4. **The user checked by hand on the live site:**
   - guest demo, Google sign-in, navigation
   - private Blob upload and download
   - Resend email: the "You already have an account" message arrived, with links on the live domain
   - three Active cron jobs at the expected UTC times
5. **Playwright smoke run against the live URL:**
   - command: `BASE_URL=https://<domain> npx playwright test …` (axe on the public pages, the guest demo, privacy and terms)
   - result: 6/6 passed
6. **Hydration project:** run locally three times with the user's dev server stopped (details under Testing and Verification).
7. **Checkpoint after approval:** committed `a635d51`, tagged `phase-9-done` on the deployed commit `4006712`, tagged `phase-10-done` and `v1.0.0` on `a635d51`, and pushed.

## Code Examples
Waiting for a deploy without access to the Vercel API, by polling the app's own health route:

```bash
for i in $(seq 1 72); do
  code=$(curl -s -o /tmp/h.json -w "%{http_code}" --max-time 15 https://<domain>/api/health || echo 000)
  [ "$code" = "200" ] && { cat /tmp/h.json; exit 0; }
  sleep 10
done
```

Warming dev-mode routes before a time-boxed assertion:

```ts
for (const path of ["/welcome?next=%2Ftoday", "/onboarding", "/today"])
  await page.request.get(path, { maxRedirects: 0 }).catch(() => undefined);
await login(page, email);
```

## Challenges Faced
- **Setup questions:** the user needed step-by-step help for every console:
  - Neon: a separate production project
  - secrets: Secret vs Config variable types
  - Upstash: Redis, not Vector
  - Blob: the "Add a read-write token" checkbox
  - Google: the authorized-domain warning
  - Vercel: the domain changed to `careerflow-ai-ch.vercel.app`; Vercel now offers Node 26.x
- **No email domain:** the user had none, so Resend could only deliver to the user's own address.
- **The hydration test didn't finish locally:**
  - First run: the redirect after sign-in to `/onboarding` took longer than the 10 s URL wait, because the first compile in dev mode was slow.
  - Then: the whole signed-in test overran 240 s, and later 600 s. Single pages took up to about 90 s on this machine that day.
- **Vercel labels Cron Jobs "Legacy"** and suggests migrating to "Schedules".

## Solutions Implemented
- **Domain change:** re-pointed `AUTH_URL` and the Google client (origin, redirect URI, authorized domain, privacy and terms links) at the new domain. The code needed no change, because nothing hard-codes the domain.
- **Email:** combined Resend's test sender with `PASSWORD_SIGNUP_EMAILS` (Phase 8) and Google sign-up, so nobody can create an account they can't verify.
- **Hydration test:** warmed the sign-in routes, which fixed the redirect timeout, and raised the time limit with a comment citing the measurement. Its incomplete result is reported plainly, alongside the hydration guard that runs in every production E2E test.
- **Cron:** left as is; the jobs still run. Migrating to Schedules is recorded as a possible later change, to be based on Vercel's own guide.

## Key Learnings
- **A health route that touches the database** is the simplest deploy signal when you can't use the platform API: it proves build, migration and connection in one request.
- **Split live verification:** read-only `curl` checks by the agent, and the account- and secret-dependent flows by the user. Neither needs credentials shared in chat.
- **`BASE_URL` smoke runs** reuse the E2E suite against production, if you choose tests that need no test mailbox or seeded data.
- **Platform dashboards change often** (Secret/Config types, the Blob token checkbox, Cron → Schedules). Walk the user through what is actually on their screen rather than from memory, and correct earlier advice when the screen shows something better (Node 26.x instead of 24.x).
- **When a timing-based test keeps failing,** measure where the time goes before raising limits further, and report an incomplete check as incomplete.

## Testing and Verification
These results were observed on 2026-12-02:

| Check | Result |
|---|---|
| Vercel production build + migrations | Succeeded (deployed `4006712`) |
| `/api/health` | `status: ok`, `db: ok` |
| curl smoke (status codes, headers, providers, invite-only note) | All as expected |
| Manual (user): guest demo, Google sign-in, navigation, Blob upload/download, Resend email, cron jobs listed | All confirmed by the user |
| Playwright smoke against the live URL | 6/6 passed |
| Hydration project (local dev) | **Incomplete:** public pages passed; the signed-in test timed out (time limit 240 s, then 600 s) after about 45 of 50 pages, with no mismatch reported on any page it reached |

- **Not yet observed:** an actual cron run (the first runs were 4–9 h away when this was written).

## Future Improvements
- **Confirm cron runs** (Invocations = 1, status 200) after the first day.
- **Re-run the hydration project** on an idle machine or in CI.
- **A verified Resend domain,** so password sign-up can be opened to everyone.
- **Optional migration** from Vercel Cron Jobs to Schedules, following Vercel's guide.
- **A LinkedIn-specific rule** in the capture parser, built from a real pasted LinkedIn job.
- **Direct browser-to-Blob uploads** to lift the 4 MB upload limit.
- **CI on GitHub Actions,** running lint, typecheck, unit tests and the build on every push.
