# CareerFlow AI — Phase 4: Career Library & AI

## Date
2026-12-01

## Objective
Add the career library and an optional, guarded AI copilot to CareerFlow AI (`Chapter_03.5_JobFit/CareerFlowAI/`):
- **Library:** resume, cover-letter and portfolio versions.
  - The snapshot rule: a version sent with an application never changes, and editing it creates a new version (scenario 5).
  - PDF/DOCX upload with text extraction.
  - Evidence items backed by verbatim source quotes, and STAR stories.
- **Fit:** a transparent Local Rules assessment (70% required, 30% preferred) that works with no AI at all.
- **AI copilot:** a provider layer with guardrails, where every result is a draft the user accepts. It must behave safely with no provider, malformed output, timeouts, cancellation and prompt injection (scenario 11).
- **Interview prep:** a question bank, timed practice with a self-scored rubric, and an AI mock interview.

## Tools and Technologies Used
- **App stack:** Next.js 16.4.6 (App Router, Cache Components) and React 19 with TypeScript strict; Prisma 7.10.1 on Neon Postgres.
- **AI SDKs:**
  - `@anthropic-ai/sdk` 1.9.0: `beta.messages.parse` with `betaZodOutputFormat`, and server-side refusal fallbacks
  - `openai` 7.57.0: `responses.parse` with `zodTextFormat`
  - Ollama through `/api/chat` with a JSON-schema `format`, on a loopback address only and never in production
- **Text extraction:** `unpdf` for PDF and `mammoth` for DOCX. File types are detected from magic bytes.
- **Validation:** Zod 4, which validates every AI output again after the SDK has parsed it.
- **Testing:** Vitest for unit and API tests; Playwright with `@axe-core/playwright` for E2E, accessibility and hydration.

## Steps Performed
1. **Domain rules.** Wrote the pure rules first, each with hand-derived unit tests:
   - `skills.ts`: a skills dictionary, alias matching, and splitting requirements into required and preferred
   - `fit.ts`: weighted score, bands, an "insufficient evidence" state, and an inputs hash for staleness
   - `ai-guardrails.ts`: untrusted-data wrapping, the unsupported-claim checker, and the monthly cap
   - `library.ts`: version-edit planning, word diff, bullet edits, and template drafts
2. **AI layer.** Built `src/server/ai/`:
   - a provider interface with Anthropic, OpenAI, Ollama and a deterministic mock provider
   - a registry that picks the user's key, then the server key, then Local Rules
   - `runAI()`, which handles the cap, abort/timeout and Zod re-validation, logs usage without any content, and maps errors to typed codes
3. **Services:**
   - **Library:** documents, versions with the snapshot rule, evidence with quote verification, and stories.
   - **Fit:** Local Rules assessments, saved with a staleness flag.
   - **AI features:** drafts, where accepting is the only step that writes data.
   - **Prep:** the question bank, practice sessions and mock-interview turns. Each answer is saved before the AI call is made.
4. **Snapshot lock.** Added `lockSubmittedVersions()`. Create, update and move-to-Applied call it inside the same transaction.
5. **Routes, pages and UI.** Generated about 35 routes and the library and prep pages from small scratchpad Python scripts. Then built:
   - the Fit tab and the AI action dialog (preview → Generate/Cancel/Retry → Local Rules fallback)
   - draft cards with unverified claims highlighted, and tailoring diffs with a checkbox per change
   - Settings → AI
6. **Tests.** Added 22 unit tests, 14 API tests and 4 E2E specs. Extended the accessibility and hydration page lists to the new pages.
7. **Records.** Logged decisions D50–D62 and updated the README. After the user approved, I committed and tagged `phase-4-done`.

## Code Examples
Structured output with Claude, with refusal and truncation handled before the output is trusted:

```ts
const res = await client.beta.messages.parse(
  {
    model, max_tokens, system, messages: [{ role: "user", content: prompt }],
    betas: ["server-side-fallback-2026-07-01"], fallbacks: "default",
    output_config: { format: betaZodOutputFormat(schema), effort },
  },
  { signal },
);
if (res.stop_reason === "refusal") throw new AIError("REFUSED", "The model declined this request.");
if (res.stop_reason === "max_tokens") throw new AIError("INVALID_OUTPUT", "The response was cut off.");
const value = schema.parse(res.parsed_output); // re-validate; never trust the SDK parse alone
```

Rounding a fit score without the floating-point trap (52.5 must show as 53):

```ts
Math.round(Number((100 * (eff.required * ratio(required) + eff.preferred * ratio(preferred))).toFixed(6)));
```

## Challenges Faced
- **False skill matches.** A plain dictionary matched everyday words:
  - "you will **excel**", "the **rest** of the team", "we are **hiring**"
  - "Node.js" also counted as "js"
  - single words on their own line were treated as section headings, which flipped required and preferred
- **Floating point.** 0.7 × 0.5 + 0.3 × 0.583… came out as 52.4999…, so a score that should round to 53 showed 52.
- **Claim checker.** "At Globex I led…" captured "Globex I" as the employer name.
- **A hung cancel test.** The abort signal had fired before the mock provider started waiting, so the request never resolved.
- **Hidden debug output.** Vitest swallowed console output while I was debugging the claim checker.
- **OpenAI error classes** are not exported from the default entry point.
- **A flaky Phase 2 test.** The keyboard-drag test failed 1 time in 3 because it pressed keys before dnd-kit had started the drag.

## Solutions Implemented
- **Skill matching:**
  - Removed ambiguous aliases and added an `AMBIGUOUS_NAMES` list (excel, go, swift, rust); these match only in explicit forms.
  - Added a dot to the alias lookbehind (`(?<![\p{L}\p{N}.])`).
  - Tightened heading detection: bullets are never headings, and a heading needs ":" or "#" or a known heading word.
- **Rounding:** round to 6 decimals before `Math.round`, locked in by a unit test for the 0.525 → 53 case.
- **Claim checker:** an employer name now stops at pronouns and common stop words.
- **Cancel:** the mock checks `signal.aborted` before it waits, and `runAI()` throws CANCELLED or TIMEOUT before calling any provider if the signal has already fired.
- **Debugging:** ran the domain module directly with `npx tsx -e "import('file:///…')"` to see the output.
- **OpenAI:** imported `ContentFilterFinishReasonError` and `LengthFinishReasonError` from `openai/core/error`.
- **Flaky test:** it now waits for dnd-kit's live-region announcements ("… is over Wishlist", then "… is over Applied"). It then passed 5 out of 5 runs.

## Key Learnings
- **Treat every model output as untrusted.** Check `stop_reason`, validate with Zod again, and write nothing until the user accepts a draft. This makes malformed output, refusals and cancellations harmless by construction.
- **A deterministic mock provider with markers** (`[[mock:malformed]]`, `[[mock:slow]]`, `[[mock:refusal]]`) lets the failure paths of scenario 11 be tested end to end without spending money or depending on a live model. Real-provider behaviour still needs a separate, explicitly reported check.
- **Check cancellation before you start, not only while waiting.** An already-aborted signal is the easiest race to miss.
- **Keyword matching needs a curated list of negative cases.** Unit tests written from realistic job descriptions found more bugs than the happy-path tests did.
- **Lock immutable versions in the same transaction as the stage move** that makes them immutable. Then there is no window in which a sent resume can still be edited.
- **E2E tests should wait on what the app says, not on time.** Waiting for accessibility announcements fixed the drag-test flake without adding sleeps.

## Testing and Verification
These results were observed from runs on 2026-12-01:

| Check | Result |
|---|---|
| `npm run lint`, `npm run typecheck`, `npm run format:check` | exit 0, clean |
| Unit tests (Vitest) | 13 files, 237/237 passed |
| Domain coverage | 93.63% statements, 85.17% branches, 96.01% functions, 96.43% lines |
| API tests against the Neon `test` branch | 6 files, 79/79 passed |
| `npm run build` | succeeded, 86/86 routes |
| Playwright E2E, first full run | 34 passed, 1 failed (the flaky Phase 2 keyboard-drag test) |
| Playwright E2E, rerun after the fix | 35/35 passed (9.4 min), including accessibility and hydration on the new pages |

- All automated AI tests used the mock provider. No live Claude, OpenAI or Ollama call was made.
- Real-provider code was checked against the SDK types only.

## Future Improvements
- **Phase 8:** a Vercel Blob storage adapter. Local development stores files in `./uploads`.
- **Phase 5:**
  - a fit-band filter on the Applications list
  - a Documents tab on the job page (the API already supports it)
  - an AI summary in the weekly review
- **AI:** a live smoke test against a real provider with a user-supplied key, reported separately.
- **Skills dictionary:** grow it beyond about 75 skills, and possibly let users tune aliases.
- **Scanned PDFs:** optional OCR. Today the user is asked to paste the text.
