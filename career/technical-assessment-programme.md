# Richardsyops — Technical Assessment Programme

## Purpose
Measure practical ability, not confidence or memorised definitions. Target: junior frontend/web development readiness, with a backend extension.

## Stage 1 — Fundamentals diagnostic
1. Build a semantic contact form with labels and helpful error text.
2. Create a responsive two-column layout that stacks on narrow screens.
3. Explain the CSS box model and demonstrate border-box sizing.
4. Filter an array of objects by a search string.
5. Explain == versus === with examples.
6. Add event delegation to a dynamic list.
7. Fetch JSON and show loading, success, empty, and error states.
8. Create a feature branch, make two commits, and explain conflict resolution.

## Stage 2 — Build challenge
Build a small member directory using synthetic data:
- Add, edit, and delete with confirmation
- Search/filter and empty state
- Responsive layout
- Local persistence, clearly labelled as local-only and not secure multi-user storage
- README and manual test plan

Acceptance: no dead controls, no unsafe HTML interpolation, clear validation, keyboard usability, readable documentation.

## Stage 3 — Backend extension
Create a small FastAPI CRUD API with request validation, SQLite persistence, meaningful status codes, error handling, basic tests, and environment-based configuration. Explain how server-side authentication and per-user authorization would be added. Do not fake security.

## Scoring (100 points)
- Correctness and edge cases: 25
- Code structure/readability: 15
- UX/accessibility: 15
- Validation/error handling: 15
- Testing: 15
- Explanation/trade-offs: 10
- Git/README discipline: 5

Pass target: 70/100 with no critical security or data-loss issue. Repeat weak sections before advancing.

## Weekly routine
Three coding sessions, one debugging session, one concept review, and one spoken project explanation. Record scores and recurring mistakes.
