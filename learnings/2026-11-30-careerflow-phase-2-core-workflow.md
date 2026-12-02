# CareerFlow AI — Phase 2: Core Workflow

## Date
2026-11-30

## Objective
Build the core job-tracking workflow of CareerFlow AI in `Chapter_03.5_JobFit/CareerFlowAI/`:
- the applications board and table with shared filters, saved views and bulk actions
- stage moves that follow the date rules (first-submission date, closed reason, undo, conflict handling)
- the job detail page, quick add and paste capture, and duplicate detection
- archive, Trash, restore and permanent delete
- stage management, CSV/Excel import and CSV/Excel/PDF export
- the Today agenda with next best actions, and workspace search

## Tools and Technologies Used
- **Framework:** Next.js 16.4.6 (App Router, Cache Components, Partial Prefetching), React 19, TypeScript strict.
- **Data:** Prisma 7.10.1 on Neon Postgres, with optimistic concurrency through a `version` column.
- **UI:**
  - TanStack Query for server state
  - `@dnd-kit` for the board
  - `@tanstack/react-virtual` for the table
  - Radix UI, Tailwind 4 and sonner toasts
- **Files:** `papaparse` for CSV, `exceljs` for Excel, `pdf-lib` for PDF, `sanitize-html`.
- **Testing:** Vitest (unit and API against a Neon test branch), Playwright with `@axe-core/playwright`, and a new `hydration-dev` Playwright project.

## Steps Performed
1. **Domain rules.** Wrote them as pure functions:
   - `stage-move.ts`: the first-submission date and the closed reason
   - `duplicates.ts`: URL normalization and dedupe keys
   - `csv-safe.ts`: neutralizing spreadsheet formulas
   - `import-mapping.ts`: legacy status mapping, DMY/MDY dates and stable hashes for idempotent re-import
   - `capture.ts`, `compensation.ts`, `today.ts` and `diff.ts`
2. **Services.** Added services for applications, stages, organize (tags, saved views, search), import/export and Today. Every multi-step write runs in one transaction and records Activity.
3. **Routes.** Added about 30 REST routes through the shared `route()` wrapper, which handles auth, CSRF origin checks, rate limiting, Zod validation and typed errors. Requests for another workspace's records get 404.
4. **UI.**
   - The board, table and mobile card list, with toolbar, filters, bulk bar and Trash view.
   - The detail page (overview, job description and activity tabs), quick add with a paste-capture tab, and the Stages and Import & export settings pages.
5. **One stage-move provider.** Drag, keyboard, menu and detail-page moves all use it, so the date prompt, the closed-reason prompt, Undo and the conflict dialog behave the same everywhere.
6. **Tests.** Wrote unit, API and E2E tests covering spec scenarios 1, 3, 6, 8 and 9, plus the import part of scenario 7.
7. **Records.** Recorded decisions D25–D37 in DECISIONS.md, updated the README, then committed and tagged `phase-2-done` after the user approved.

## Code Examples
An editable form that survives background refetches without losing edits:

```ts
export function useEditableSnapshot<S, F>(server: S, version: number, toForm: (s: S) => F) {
  const [s, setS] = React.useState(() => ({ version, base: toForm(server), form: toForm(server) }));
  const dirty = !same(s.base, s.form);
  // Adopt a newer server version only while the user has no unsaved edits.
  if (version !== s.version && !dirty) setS({ version, base: toForm(server), form: toForm(server) });
  // ...setForm, commit(newVersion), resetTo(server, version), discard
}
```

Reading route params inside Suspense, so the shared App Shell stays URL-independent:

```tsx
export default function ApplicationPage({ params }: { params: Promise<{ id: string }> }) {
  return (
    <Suspense fallback={<Skeleton className="h-96" />}>
      <ApplicationById params={params} />
    </Suspense>
  );
}
```

## Challenges Faced
- **Lost edits.** A refetch when the window regained focus remounted the detail forms. Unsaved edits were silently thrown away, and the expected 409 conflict never happened.
- **Stale data after a move.** A quick second move used the old version and asked for the application date again.
- **Keyboard drag.** dnd-kit's default keyboard sensor couldn't move a card into an empty column.
- **Hydration mismatches.** React's production build silently patches text mismatches, so the production E2E tests couldn't catch them.
- **Two dev servers.** Running a second `next dev` in the same folder made both rewrite `next-env.d.ts`. They kept reloading each other: 122 reloads in 25 seconds.
- **Build problems.**
  - `new Date()` during render and `usePathname()` outside Suspense failed the Cache Components prerender.
  - A dynamic file-storage path made Turbopack trace the whole project.
- **Dev-only warning.** After the gate report, the user found a Next.js "URL data outside of Suspense" warning on `/applications/[id]`.
- **CSV BOM test.** `Response.text()` strips the byte-order mark, so a test that checked for it on the decoded text failed.

## Solutions Implemented
- **Editable forms.** Added the `useEditableSnapshot` hook. Profile, Preferences and the detail forms now keep their edits and adopt newer server data only when nothing is unsaved. "Load latest" refetches and resets on purpose.
- **Moves.** A successful move now writes the server's response (version, stage, date) into every cached copy immediately.
- **Keyboard drag.** Wrote a column-aware coordinate getter: Left/Right jump between stage columns, Up/Down reorder within one.
- **Hydration.** Formatters now take an explicit locale and time zone, and clock-dependent text renders only on the client. A `hydration-dev` Playwright project runs `next dev` in a separate dist folder, and it is skipped while the user's own dev server is running.
- **Build fixes.**
  - "Today" is computed when an event happens, not during render.
  - `usePathname` sits inside Suspense.
  - The storage root is statically `./uploads`.
- **Route params.** The detail page passes the unawaited `params` promise into a Suspense-wrapped child (D37).
- **CSV BOM test.** It now checks the raw bytes.

## Key Learnings
- Under Cache Components and Partial Prefetching, anything URL-specific (`params`, `searchParams`, `usePathname`) or clock-based must sit behind Suspense or run at event time. The dev overlay's "insights" catch cases that the build and production tests never show.
- Optimistic UI needs both halves: show the change immediately, then write the authoritative server result back into the cache. Without the write-back, the version used by the next action is stale.
- A remount driven by refetching is an invisible way to lose data. Tests for concurrent edits should edit, refocus and then save, not just save from two tabs.
- Production React hides hydration bugs, so they need a dedicated dev-mode test that captures window errors.
- On Windows, a dev server owns its folder's generated files, so a second dev server in the same folder needs its own dist directory and a guard.

## Testing and Verification
Final run before approval:
- `lint`, `typecheck` and `format:check`: clean
- unit: 190/190 passed (domain coverage 93.14% of statements, 86.27% of branches)
- API: 50/50 passed against the Neon test branch
- `build`: succeeded (46 routes)
- E2E: 24/24 passed on desktop and mobile Chromium, including axe accessibility checks

After the Suspense fix, the Phase 2, hydration and accessibility specs were rerun on a fresh production build: 17/17 passed.

The `hydration-dev` project was **skipped** in both runs because the user's own `next dev` was running in the folder. That check has not been run since Phase 2 changes landed.

## Future Improvements
- Run `npm run test:hydration` with the user's dev server stopped.
- Replace the `window.prompt` used to name saved views with a proper dialog.
- Add the Tasks, Interviews, Contacts and Offer tabs to the detail page (Phases 3–5).
- Use the rich-text editor (Tiptap) for notes.
- Add a scheduled Trash purge (Phase 3 cron).
- Let bulk "Close" ask for a reason.
- Recheck the dev-tooling audit advisories in Prisma's CLI tooling.
