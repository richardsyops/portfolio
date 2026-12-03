# Richardsyops — Project Credibility Audit

**Status:** provisional desk audit, not a source-code or runtime audit.  
**Date:** 2026-12-03

## Executive decision

Pause new projects. The next objective is to make a small set of existing projects credible through clean setup instructions, working demos, screenshots, tests, and accurate case studies.

### Provisional portfolio order

| Priority | Project | Portfolio role | Evidence confidence | Main promotion blocker |
|---|---|---|---|---|
| 1 | Multi-LLM Unified Workspace | Main full-stack application | Medium | Runtime reliability, API-key handling, authorization and data isolation |
| 2 | JAMB CBT Simulator | Interactive user-facing application | Medium | Question accuracy, timer/navigation edge cases |
| 3 | Nkiru's Kitchen | Multi-page business website | Medium-low | Illustrative menu/images; no real ordering or contact backend |
| 4 | Richardsyops portfolio website | Professional front door | Medium-low | Visual QA, links, responsive behavior, accessibility |
| 5 | Voidwalker website | Frontend interaction showcase | Medium-low | Verify all pages, links, keyboard and touch behavior |
| Hold | Family Location Tracker | Security-sensitive engineering case study | Low until reviewed | Consent, authorization, location privacy, Firebase rules and reliability |

Family Location Tracker remains out of active promotion until its security and privacy review is complete.

## Scoring rubric

Score each dimension from 1 (weak/absent) to 5 (strong and evidenced):
- Problem usefulness — 20%
- Implementation depth — 20%
- Code quality and structure — 15%
- Reliability and security — 20%
- Presentation and accessibility — 10%
- Evidence: demos, screenshots, tests, documentation — 15%

Weighted score = sum of (dimension score / 5 × weight). Do not score appearance alone. Do not assign final scores until the project has been run and inspected.

## Project-specific checks

### Multi-LLM Unified Workspace
Verify that API keys stay server-side; sessions and uploads are scoped correctly; upload size/type limits exist; provider timeouts and malformed responses fail safely; untrusted Markdown cannot execute HTML/scripts; and a clean install works from the README.

Promotion gate: clean install, smoke test, security review, screenshots, and a short demo.

### JAMB CBT Simulator
Verify timer boundaries, answer persistence during navigation, question/answer accuracy, mobile layout, keyboard behavior, and scoring explanation. Clearly state that the score is a practice conversion, not official JAMB scoring. LocalStorage profiles are convenience features, not secure accounts.

Promotion gate: test complete question flows, timer boundaries, reload behavior, and known scoring examples.

### Nkiru's Kitchen
Verify every page, navigation link, search/filter, and mobile layout. Menu entries and prices must be labelled illustrative. Images must not imply they are actual business inventory. The contact form must clearly disclose that it does not send or store messages.

Promotion gate: responsive QA, broken-link check, image fallback, and demo disclaimer.

### Portfolio website
Verify all case-study and demo links; theme persistence and contrast across all themes; keyboard/touch navigation; reduced-motion behavior; search/filter empty states; and accurate project limitations.

Promotion gate: test every page at mobile, tablet, and desktop widths.

### Voidwalker
Verify all pages render without errors; mobile navigation works with touch, keyboard, Escape, and focus management; reduced-motion is respected; and removed contact functionality is not advertised as working.

Promotion gate: multi-page visual QA and accessibility pass.

## Evidence checklist

- [ ] One-sentence problem statement
- [ ] Clear role and technologies
- [ ] Three to five screenshots from the actual running app
- [ ] Working demo or explicit explanation if none exists
- [ ] Setup tested from a clean checkout
- [ ] Known limitations and next improvements
- [ ] At least one meaningful test or repeatable manual test plan
- [ ] No secrets, tokens, private data, or real user records
- [ ] README matches actual implementation
- [ ] No unsupported claims about clients, users, revenue, or production use

## First computer-session checklist

1. Pull each active PR branch and inspect the diff.
2. Run each project using its README.
3. Record failures before changing code.
4. Capture desktop and mobile screenshots.
5. Run available validators, linters, and tests.
6. Verify demo URLs and repository links.
7. Update this audit with evidence-backed scores.

A project is not portfolio-ready because it exists on GitHub. It is ready when another person can understand it, run it or inspect a credible demo, and trust the claims made about it.
