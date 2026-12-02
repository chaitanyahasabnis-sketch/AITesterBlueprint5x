# CareerFlow AI — Phase 7: Hardening (Security, Scenarios, Performance, Documentation)

## Date
2026-12-02

## Objective
Finish Stage A of CareerFlow AI (`Chapter_03.5_JobFit/CareerFlowAI/`):
- **Security review** against section 6 of the spec, including share links, restore and prompt injection.
- **Accessibility pass.**
- **Performance:** Lighthouse on key pages, plus PWA installability.
- **All 15 mandatory scenarios green**, including 13 (keyboard and mobile) and 15 (isolation for every entity type).
- **Coverage:** at least 80% on domain and service code.
- **Full README.**

At the user's request, Phase 7 also added Swagger/OpenAPI API documentation, an architecture document, a user guide and a testing document.

## Tools and Technologies Used
- **App stack:** Next.js 16.4.6 (Turbopack, Cache Components), Prisma 7 on Neon Postgres, TypeScript strict.
- **Testing:** Vitest (unit and API, coverage via v8, `import.meta.glob` route discovery); Playwright with `@axe-core/playwright` (E2E, mobile, offline, hydration, Chrome DevTools Protocol `Page.getInstallabilityErrors`).
- **Performance:** Lighthouse 13.6.0, driven through a persistent Playwright Chromium profile.
- **API docs:** Zod 4 `z.toJSONSchema` for OpenAPI 3.1; `swagger-ui-dist` 5.35.0, served locally in development only.
- **Diagrams:** Mermaid (architecture, sequence and ER diagrams).

## Steps Performed
1. **Route sweep** (`tests/api/route-sweep.test.ts`): discovers every route file and checks 177 method/route pairs.
   - Signed out → 401, except an explicit, documented public allowlist.
   - Every mutating route with a foreign `Origin` → 403.
2. **Scenario 15 isolation sweep:**
   - User A owns a record in every section.
   - User B calls every method of every id route with A's real ids → never 2xx; GET always 404.
   - B's lists, exports, search, calendar, ICS and analytics never contain A's marker.
   - A's full export must be byte-identical afterwards.
3. **Scenario 13:** a dedicated keyboard-only and mobile spec. Tests were also added for the five library routes that had none.
4. **Coverage:** measured over unit and API tests combined (`npm run test:coverage:all`).
5. **Security review** (`SECURITY.md`): a requirement → enforcement → evidence table, focused reviews, findings, and a `react/no-danger` lint rule.
6. **Lighthouse:** an opt-in runner (`npm run test:lighthouse`) and three optimisation passes:
   - lazy command palette and quick add, warmed when the browser is idle
   - service-worker registration after `load`
   - a single responsive layout instead of a hidden duplicate list
7. **Documentation:**
   - README rewrite.
   - `docs/ARCHITECTURE.md`, `docs/USER_GUIDE.md` (every quoted UI label checked against the code) and `docs/TESTING.md`.
   - OpenAPI 3.1 generated from `routeMeta` that `route()` now attaches to each handler, plus Swagger UI at `/api-docs`.
8. **Final full verification,** fixing each failure until everything was green. After the user approved, committed (`3bfd1f4`) and tagged `phase-7-done`.

## Code Examples
Every route is discovered from disk, so new routes are covered automatically:

```ts
const modules = import.meta.glob<Record<string, unknown>>(
  ["/src/app/api/**/route.ts", "/src/app/welcome/route.ts", "!/src/app/api/auth/**"],
  { eager: true },
);
```

The route wrapper exposes metadata that the OpenAPI generator reads, so the docs can't drift from the validators:

```ts
const routeMeta: RouteMeta = { auth: options.auth !== false, body: options.body, query: options.query,
  rateLimit: options.rateLimit, status: options.status, name: options.name };
return Object.assign(fn, { routeMeta });
```

Literal file paths only in route handlers, so Turbopack traces exactly these files:

```ts
case "swagger-ui.css":
  return { body: await readFile(join(process.cwd(), "node_modules/swagger-ui-dist/swagger-ui.css")), type: "text/css" };
```

## Challenges Faced
- **Non-deterministic export.** The isolation sweep failed only in the combined run: demo rows with equal timestamps came back in a different order, so unchanged data produced a different checksum.
- **Mobile performance.** It stayed at 77–88 on the data pages, with about ±6 points of run-to-run noise. Each Lighthouse run took about 10 minutes, so iterating was slow.
- **Endless reload loop.** `next dev` reloaded about 170 times in 15 s. Cause: the Swagger asset route read files through `join(process.cwd(), ...parts)`, so Turbopack watched the whole project. Every write to Next's own dev log then rebuilt and reloaded.
- **The loop survived the code fix,** but only in long E2E runs. The E2E dev folder `.next-e2e` held a 1.9 GB persistent Turbopack cache with the stale module graph. A file-watcher probe showed no file changes at all, which ruled out the file system.
- **Regressions from the performance changes:**
  - lazy-loaded dialogs couldn't open offline (their code was never cached)
  - keyboard tests typed before the palette had loaded
- **Time-dependent test.** A test computed "today" in UTC. Right after 2 a.m. in India that is still yesterday, so the task landed in Overdue.
- **Small but costly:**
  - Prettier re-padding tables broke text anchors for scripted edits.
  - ESLint scanned the generated coverage folder.
  - `swagger-ui-dist` brings a Scarf install-time telemetry hook.

## Solutions Implemented
- **Export:** every query has a total order (natural sort, then `id`; composite keys for join tables), plus a regression test for a stable checksum (D88).
- **Mobile performance:** the measured gains were kept and the rest reported honestly. The remaining options (paginated mobile list, progressive board) were documented as a product decision (D89).
- **Reload loop:**
  - literal file paths (D91)
  - the hydration dev server deletes `.next-e2e` before every run and runs with the MCP endpoint off (D92)
  - `fullLoad()` warms each route before checking hydration
- **Performance regressions:** dialogs are warmed via `requestIdleCallback`, and tests wait for the dialog before typing.
- **Time-dependent test:** "today" is computed in the user's own time zone.
- **Small issues:** line-based anchors for edits; generated folders added to ESLint and Prettier ignores; Scarf blocked by npm 12 `allowScripts` and `scarfSettings.enabled = false`.

## Key Learnings
- **Generated sweeps beat hand-written lists.** Discovering routes from the file system means a new endpoint can't silently skip the auth, CSRF or isolation checks.
- **Byte-for-byte comparisons find bugs you weren't looking for.** The isolation snapshot exposed a determinism bug in the export checksum.
- **In Next 16 with Turbopack, a dynamic `fs` path in any route can make the dev server watch everything.** Persistent caches can keep that broken state alive after the code is fixed, so clean test build caches.
- **Watch both performance and correctness after an optimisation.** Lazy loading improved blocking time but broke offline use until the chunks were warmed.
- **Probe before guessing.** Small scripts that counted navigations, watched files and listed pending requests located each problem in minutes.
- **Report measurements with their noise and conditions.** Mobile Lighthouse scores on a busy developer machine vary by about ±6 points.

## Testing and Verification
These results were observed in the final run on 2026-12-02:

| Check | Result |
|---|---|
| Lint, typecheck (app + service worker), Prettier | clean |
| Unit (Vitest) | 16 files, 316/316 passed |
| API (Vitest, Neon `test` branch) | 11 files, 297/297 passed |
| Build | succeeded, 129 routes, no warnings |
| Playwright E2E | 51/51 passed (39 desktop, 10 mobile, 2 hydration) |
| Coverage, domain | 95.64% statements, 88.04% branches, 97.41% functions, 97.62% lines |
| Coverage, services | 85.07% statements, 69.55% branches, 88.47% functions, 89.07% lines |
| Lighthouse desktop (6 key pages) | 100 in every category |
| Lighthouse mobile | accessibility, best practices and SEO 100; performance 94–100 on public pages, 77–88 on data pages |

- **All 15 mandatory scenarios** are automated and passing.
- **Earlier full runs failed** before the fixes above. The final run is the one reported.
- **Lighthouse was last measured before the final two small loading tweaks.**
- **Not automated:** the update prompt, the browser install prompt, real AI providers and email delivery.

## Future Improvements
- **Product decisions still open:**
  - rich text (Tiptap + sanitizer) versus keeping plain text (D86)
  - a paginated mobile list and a progressive board for 90+ mobile performance (D89)
- **Coverage:** raise service branch coverage above 70%.
- **Stage B (Vercel):**
  - Blob storage
  - large-restore uploads past the 4.5 MB request limit
  - re-checking cookies and headers on the real domain
  - CI on GitHub
  - optionally publishing the docs as the wiki
