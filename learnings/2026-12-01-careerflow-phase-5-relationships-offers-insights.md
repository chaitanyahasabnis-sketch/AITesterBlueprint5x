# CareerFlow AI — Phase 5: Relationships, Offers & Insights

## Date
2026-12-01

## Objective
Add the relationship, offer and insight layer to CareerFlow AI (`Chapter_03.5_JobFit/CareerFlowAI/`):
- **Relationships:**
  - companies, contacts and logged interactions, each interaction flagged as an employer reply and/or automated
  - outreach templates with placeholders that are only ever copied, never sent
- **Job detail:** Contacts, Documents and Offer tabs, plus an interview center listing rounds across all jobs.
- **Offers:**
  - side-by-side comparison with honest annualizing and mixed-currency rules
  - a weighted score that explains itself
  - a negotiation history
- **Insights:**
  - analytics that show the sample size and use "—" instead of a fake 0%; scenario 10
  - goals with streaks, and a weekly review with an optional AI summary draft
- **Data ownership:** a full export with a checksum (the export part of scenario 7), legacy JSON import, and permanent account deletion.

## Tools and Technologies Used
- **App stack:** Next.js 16.4.6 (App Router, Cache Components) and React 19 with TypeScript strict; Prisma 7.10.1 on Neon Postgres.
- **Charts:** Recharts 3.11.3, with chart colors defined as CSS tokens (`--viz-1/2/3`) and checked with a palette validator (contrast and colour-blind separation) in light and dark mode.
- **Export:** jszip 3.10.1 for the ZIP export; Node `crypto` for the SHA-256 checksum.
- **Validation:** Zod 4 for every query and body, including date-range limits on analytics.
- **Testing:**
  - Vitest for unit and API tests; the API tests run against a separate Neon `test` branch.
  - Playwright with `@axe-core/playwright` for E2E, accessibility, mobile and hydration checks.

## Steps Performed
1. **Domain rules first.** Wrote pure modules, each with unit tests whose expected values were worked out by hand:
   - `analytics.ts`: cohort funnel, rates as `{num, den, value}`, medians, stage durations from completed stints only, weekly activity buckets
   - `offers.ts`: annualizing (monthly ×12, hourly ×2080, one-time kept separate), currency conversion, and the weighted comparison
   - `goals.ts`: weekly counts and the streak rule
   - `templates.ts`: placeholder filling that reports anything left unfilled
   - `views.ts`: the starter saved views
2. **Schema.** Wrote one migration by hand and checked it with `prisma migrate diff`. It adds:
   - `UserPreferences.offerWeights`
   - `JobApplication.fitBand` and `fitScore`, plus an index for the Fit filter
   - a backfill from each job's latest fit assessment using `DISTINCT ON`
3. **Services:** network, offers, analytics, goals, export and account deletion. They:
   - run every query scoped to the signed-in user's workspace
   - use version checks on edits (409 on conflict)
   - return 404 for records in another workspace
4. **Routes and UI.** Generated about 30 routes from a scratchpad Python script, then built:
   - the network pages, the offers page and the three new job tabs
   - analytics with a shared chart kit: formula popover, table view, PNG and CSV export
   - goals and weekly review, the interview center, and five settings pages
5. **Tests.** Added 23 unit tests, 17 API tests and 5 E2E specs. Extended the accessibility and hydration page lists to every new page and tab.
6. **Records.** Logged decisions D63–D78 and updated the README with an analytics-definitions table. After the user approved, I committed (`73a03d6`) and tagged `phase-5-done`.

## Code Examples
A rate that is honest about an empty denominator (shown as "—", never 0%):

```ts
export function ratio(num: number, den: number): number | null {
  return den > 0 ? num / den : null;
}
const rate = (num: number, den: number): Rate => ({ num, den, value: ratio(num, den) });
```

Weighted offer score. When any offer's pay can't be converted to the display currency, the pay criteria are dropped for every offer rather than guessed:

```ts
// score = Σ(weight × normalized) / Σ(weight) × 100, rounded to 1 decimal
score: totalWeight > 0 ? Math.round((sum / totalWeight) * 1000) / 10 : null,
```

Transactions must not run queries in parallel on one connection:

```ts
// Before: await Promise.all([loadApp(tx, a), loadApp(tx, b)]);  // pg deprecation warning
const first = await loadApp(tx, a);
const second = await loadApp(tx, b);
```

## Challenges Faced
- **Isolation gap.** Listing another user's job documents returned 200 with an empty list instead of 404, so it looked like the job existed.
- **Required-field labels.** The visual " *" marker became part of the accessible name, so exact `getByLabel` lookups failed in E2E.
- **"Highest" offer badge.** It only appeared when pay could be compared, so it vanished whenever offers used different currencies.
- **Lost dialog role.** Passing `role={undefined}` to the contact page's dialog removed its `dialog` role, so screen readers didn't announce it. The axe scan caught it.
- **Ambiguous menu items.** The "delete view" menu items had the same accessible names as the views themselves.
- **Mobile overflow.** On the Delete account page, the long email inside the confirmation label pushed the page wider than the phone screen. The delete button sat under another element, and the test timed out after 120 s.
- **Driver warning.** A Phase 2 save ran two queries at once on one transaction, which `pg` reports as deprecated.

## Solutions Implemented
- **Isolation:** added `listApplicationDocuments()`, which checks that the job is in the user's workspace and returns 404 otherwise. An API test now covers it.
- **Labels:** the E2E tests use `getByRole("textbox", { name, exact: true })`.
- **Badge:** it is now computed from any non-null scores. The test sets the display currency explicitly.
- **Dialog role:** the dialog now uses a conditional spread (`{...(dialog === "delete" ? { role: "alertdialog" } : {})}`), so other dialogs keep their default `dialog` role.
- **Menu items:** delete items got their own `aria-label="Delete view …"`.
- **Mobile overflow:**
  - the confirmation label is now short, with the email in a `break-all` description below it
  - the settings grid is single-column on small screens
  - the mobile test now checks that the page doesn't scroll sideways
- **Driver warning:** the two transaction queries now run one after the other.

## Key Learnings
- **Store a rate's numerator and denominator, not just the percentage.** "—" and "n = 2" then come for free, and the chart, table and CSV can't disagree.
- **Comparisons should refuse what they can't justify.** Dropping pay from a score when a conversion rate is missing, and saying why, beats silently treating the amount as zero.
- **Isolation tests must cover "list" routes, not just "get by id".** A list that comes back empty can still leak that the parent record exists.
- **Accessibility scans find real bugs, not just style issues.** Here they found a lost dialog role and duplicate accessible names.
- **Mobile E2E catches layout bugs that unit tests can't.** A single long string broke a destructive flow on phones. Asserting "no horizontal scroll" turns the symptom into a permanent check.
- **Hand-derived expected values keep analytics honest.** The scenario-10 fixture checks the funnel, rates and medians against numbers worked out on paper, not against the code under test.

## Testing and Verification
These results were observed from runs on 2026-12-01:

| Check | Result |
|---|---|
| `npm run lint`, `npm run typecheck`, `npm run format:check` | exit 0, clean |
| Unit tests (Vitest) | 14 files, 260/260 passed |
| Domain coverage | 94.58% statements, 85.66% branches, 96.95% functions, 96.9% lines |
| API tests against the Neon `test` branch | 7 files, 96/96 passed |
| `npm run build` | succeeded, 114/114 routes |
| Playwright E2E, first full run | 41 passed, 1 failed (15.8 min): the mobile delete-account overflow bug |
| Playwright E2E, rerun after the fix | 42/42 passed (12.9 min), including accessibility and hydration on the new pages |

- The API suite ran before the final mobile-layout fix. Only UI and test files changed after it.
- The AI weekly summary and counteroffer drafts were tested with the mock provider only. No live model was called.
- Chart PNG export is covered by manual testing only, not by an automated test.

## Future Improvements
- **Phase 6:**
  - restore from a full export (backup and restore), reusing the export format and checksum
  - an audit log viewer
  - a read-only offline mode
  - mentor share links
- **Analytics:** apply the source, resume and role-track filters to weekly activity as well as the cohort charts.
- **Custom fields:** store numbers and dates with their own types instead of as text.
- **Goals:** custom goals beyond applications, outreach and practice (the `Goal` table is reserved).
- **Offers:** conversion between any two currencies, not only into the display currency.
- **Tests:** an automated check of chart PNG export.
