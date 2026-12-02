# CareerFlow AI — Phase 3: Tasks & Calendar

## Date
2026-12-01

## Objective
Add the tasks-and-calendar layer to CareerFlow AI (`Chapter_03.5_JobFit/CareerFlowAI/`):
- tasks and a follow-up queue
- idempotent task suggestions and weekly recurring tasks
- interview rounds that can be scheduled and rescheduled across time zones
- a calendar in the user's time zone, with all-day dates that never shift
- ICS export, in-app reminders, an opt-in email digest, and cron routes protected by a secret

## Tools and Technologies Used
- **App stack:** Next.js 16.4.6 (App Router, Cache Components) and React 19, with TypeScript strict.
- **Data:** Prisma 7.10.1 on Neon Postgres, with one additive migration.
- **New UI:** FullCalendar 6.1.22 (core, react, daygrid, timegrid and list; MIT).
- **Time zones:** the built-in `Intl` API only; no date library was added.
- **Testing:** Vitest for unit and API tests, and Playwright with `@axe-core/playwright` for E2E and accessibility.

## Steps Performed
1. **Domain rules.** Wrote the pure rules first, each with hand-derived unit tests:
   - `timezones.ts`: wall clock ↔ UTC instant, with DST gap and overlap handling
   - `ics.ts`: RFC 5545 output, escaping, 75-octet line folding
   - `tasks.ts`: views, snooze presets, weekly recurrence
   - `suggestions.ts`: deterministic suggestion keys
   - `reminders.ts`: deduplicated reminder keys
2. **Migration.** Added `UserPreferences.lastDigestOn` by hand. I confirmed it with `prisma migrate diff` against the previous schema, then applied it with `migrate deploy`.
3. **Services.** Built tasks, suggestions, interview rounds, calendar/ICS, and notifications/digest/cron.
4. **API routes.** Added about 17 routes. Every mutation is versioned, and records outside the user's workspace return 404.
5. **UI.** Built the Tasks page, the Calendar page, the Tasks and Interviews tabs on each job, the notification bell, and Settings → Notifications. Also added task completion on Today and a "Follow-up due" filter on Applications.
6. **Tests.** Wrote API tests and Playwright specs for scenario 2, scenario 4, keyboard-only use, suggestion idempotency and the bell. I also extended the accessibility and hydration page lists.
7. **Records.** Logged decisions D38–D49 and updated the README. After the user approved, I committed and tagged `phase-3-done`.

## Code Examples
Wall-clock to UTC conversion that handles DST, using `Intl` only and the "compatible" policy:

```ts
const valid = offsets
  .map((o) => local - o)
  .filter((t) => sameWallTime(new Date(t), timeZone, local))
  .sort((a, b) => a - b);
if (valid.length > 0) return { instant: new Date(valid[0]!), adjustment: valid.length > 1 ? "ambiguous" : null };
// DST gap: use the offset before the transition → lands after the gap.
return { instant: new Date(local - offsetBefore), adjustment: "gap" };
```

Accepting a suggestion idempotently:

```ts
await tx.task.createManyAndReturn({
  data: resolved.map((s) => ({ ...taskFields(s), suggestionKey: s.key })),
  skipDuplicates: true, // unique (workspaceId, suggestionKey)
});
```

## Challenges Faced
- **Time zones.** FullCalendar needs a plugin for named time zones. Without one, the "today" highlight follows the browser's zone, not the user's.
- **ICS assertions.** A long `DESCRIPTION` was folded by the ICS writer, so a substring check in the test failed even though the output was correct.
- **Accessibility.** FullCalendar's own markup failed axe in five ways:
  - chevron icons with `role="img"` and no alt text
  - an `aria-expanded` attribute on "+N more" links
  - day cells whose `aria-labelledby` didn't match their content (label-in-name)
  - other-month day numbers at 30% opacity (1.96:1 contrast)
  - event chips smaller than 24 px
- **Schema drift.** A model-mirror test caught that the Zod copy of `UserPreferences` lacked the new column.
- **Test infrastructure.**
  - Several E2E locators were ambiguous: "Date", the task title vs its "Actions for task" button, and nested `div` cards.
  - The accessibility test exceeded its 60-second timeout once it scanned about 25 pages.
- **Tooling.** A bash heredoc script with many files failed to parse, so none of the files were written. I wrote them individually instead.

## Solutions Implemented
- **Calendar time zone.** The server converts instants to wall-clock strings in the user's zone. FullCalendar runs in "UTC" mode, and `now` is the user's wall clock.
- **ICS tests.** They unfold continuation lines before matching.
- **Accessibility.**
  - Text prev/next buttons replace the icons, and `dayMaxEvents` is turned off.
  - Day cells drop the mismatched `aria-labelledby` in `dayCellDidMount`.
  - CSS restores contrast on other-month day numbers and sets a 24 px minimum height on events.
  - Month, week and list views are now scanned.
- **Schema drift.** Added the column to the Zod mirror.
- **Test locators.** Used exact role names and a container filter with `has` and `hasNot`. The long accessibility test now has a 180-second timeout.

## Key Learnings
- **Deterministic keys make "do it once" safe.** Suggestions, recurrences and reminders are idempotent when their keys come from the triggering event and a unique index enforces them. Retries and concurrent clicks then can't create duplicates.
- **Keep the two date kinds apart.** Store timed items as an instant plus the zone they were scheduled in; keep all-day items as plain dates. Mixing them is what makes deadlines drift.
- **Check expected values by hand.** Published DST dates (New York: 8 Mar / 1 Nov 2026; Berlin: 29 Mar / 25 Oct) make good fixtures.
- **Third-party widgets need their own accessibility scan.** A passing app shell says nothing about a calendar library's markup.
- **Be honest in the UI.** It now says that reminders only appear while the app is open, and that the digest is sent only when email is configured.

## Testing and Verification
Final run before approval:
- lint, typecheck and `format:check`: clean
- unit: 215/215 passed; the domain folder has 93.64% statement, 86.01% branch, 95.15% function and 96.47% line coverage
- API: 65/65 passed against the Neon test branch (15 new)
- build: succeeded (59 routes, no warnings)
- E2E: 29/29 passed on desktop and mobile Chromium, including axe on the new pages and dialogs

The first full run had one unit failure (the schema mirror) and one accessibility failure (the calendar). Both were fixed, and the complete suite was rerun.

The `hydration-dev` project was **skipped** because the user's `next dev` was running in the same folder. It has not been run for Phase 2 or Phase 3.

## Future Improvements
- Run `npm run test:hydration` with the user's dev server stopped.
- Add drag-to-reschedule in the calendar, with a confirmation that records history.
- Let the user choose the digest time once a paid cron or a per-user schedule is available.
- Offer an option to keep a round's tasks when the round is deleted.
- Replace the plain application `<select>` in the task dialog with a searchable combobox for large workspaces.
