# Richardsyops — Project Credibility Audit

**Status:** provisional desk audit with repository and CI evidence added; not a complete runtime, security, or accessibility audit.  
**Original audit:** 2026-12-03  
**Verification update:** 2026-12-04

## Executive decision

Pause new projects. The next objective is to make a small set of existing projects credible through clean setup instructions, working demos, screenshots, tests, and accurate case studies.

### Provisional portfolio order

| Priority | Project | Portfolio role | Evidence confidence | Main promotion blocker |
|---|---|---|---|---|
| 1 | Multi-LLM Unified Workspace | Main full-stack application | Medium | Runtime reliability, API-key handling, authorization and data isolation |
| 2 | JAMB CBT Simulator | Interactive user-facing application | Medium | Question accuracy, timer/navigation edge cases |
| 3 | Nkiru's Kitchen | Multi-page business website | Medium-low | Illustrative menu/images; no real ordering or contact backend |
| 4 | Richardsyops portfolio website | Professional front door | Medium | Live deployment check and full responsive/accessibility review |
| 5 | Voidwalker website | Frontend interaction showcase | Medium-low | Browser review across all pages and devices |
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

## Verification update — 2026-12-04

The following GitHub Actions runs completed successfully on the latest reviewed PR heads. These are automated repository checks; they do not prove that the full applications have been manually tested in a browser or deployed successfully.

| Project | Current review branch / PR | Reviewed head | CI result |
|---|---|---|---|
| Multi-LLM Unified Workspace | `feature/upload-limits-and-untrusted-context` / PR #2 (open draft) | `4971e9d51108e65d3a7dcce5e501b91f8f650cf6` | Passed — [run](https://github.com/richardsyops/Multi-LLM-Unified-Workspace/actions/runs/47208147714) |
| JAMB CBT Simulator | `feat/resumable-attempts-and-score-core` / PR #3 (open draft) | `88c74b554821f03ec3171e810b9d6344a3a34385` | Passed — [run](https://github.com/richardsyops/jamb-cbt-practice/actions/runs/47211696740) |
| Nkiru's Kitchen | `feat/multipage-menu-experience` / PR #3 (open draft) | `24e94256cee013bc2fafbb2c6c5e4d53184332e5` | Passed — [run](https://github.com/richardsyops/Nkiru-s-Kitchen/actions/runs/47212686705) |
| Voidwalker | `fix/portfolio-navigation-and-contact-flow` / PR #2 (open draft) | `25ad866339d179e3f9ae0e393b9131ea852b66b9` | Passed — [run](https://github.com/richardsyops/voidwalker/actions/runs/47211196711) |

All four project PRs remain open drafts. No project PR was merged as part of this verification pass.

### Source-level findings

#### Multi-LLM Unified Workspace
- The current `main` implementation still removes words such as "ignore", "disregard", and "previous instructions" during text sanitization. This can corrupt ordinary user content.
- The current `main` implementation places uploaded-file and web-search context in system-role messages. The open PR #2 moves these into a labelled untrusted user-context message and adds upload limits and tests.
- The PR explicitly retains a local-only boundary because authentication and per-user session isolation are not implemented.
- The PR's latest GitHub Actions run passed. A successful CI run does not replace a live provider smoke test or authorization review.

**Decision:** keep the project experimental and local-only. Do not describe it as a secure multi-user or production AI service.

#### JAMB CBT Simulator
- The open PR #3 adds a separate scoring/attempt-state core, validated attempt restoration, same-tab session recovery, and a service worker for offline use after an initial successful online load.
- Its README correctly says it is not an official JAMB product, local candidate profiles are not secure authentication, and sample questions require academic review.
- The latest GitHub Actions run passed.

**Decision:** keep it labelled as an independent practice simulator. Manual checks still need to cover timer boundaries, reload/recovery, full and zero scores, question accuracy, and mobile use.

#### Nkiru's Kitchen
- The current default branch is still the earlier single-page landing-page concept.
- The open PR #3 contains separate Home, Menu, Story, Contact, and Order pages; menu filtering; a local basket; quantity limits; a copyable order summary; and browser-side safeguards.
- Its PR explicitly states that the business is fictional, prices and details are sample content, and no backend, payment, delivery, or real order submission exists.
- The latest GitHub Actions run passed after earlier failed runs on previous commits.

**Decision:** present it as a fictional restaurant website concept, not a live client project or working ordering platform. The portfolio's case-study accuracy correction is in [PR #6](https://github.com/richardsyops/richardsyops.github.io/pull/6), with CI passed; browser review remains pending. Review remote image licensing/attribution before commercial reuse.

#### Voidwalker website
- The open PR #2 fixes the shared JavaScript path, improves keyboard/Escape-aware mobile navigation, removes the fake contact flow, replaces placeholder project links, removes unsupported skill percentages, and adds quality checks.
- The latest GitHub Actions run passed after earlier failures on previous commits.
- The default-branch README warns about placeholder links; review the updated README on the PR branch before promotion.

**Decision:** use the PR branch as the review candidate, then manually test all six pages at mobile and desktop widths.

#### Family Location Tracker
- The linked public repository is `Team-Daredevil/Family-location-tracker-`. Its checked-in tree currently has no root README, no visible test suite, and no GitHub Actions workflow.
- The checked-in `database.rules.json` still contains the literal `PASTE_ADMIN_UID_HERE` in admin-only read/write conditions. If those exact rules are deployed unchanged, the admin approval workflow will not function as intended.
- The rules allow approved users to read the shared `locations` collection, while each approved user writes their own location record. This is a sensitive access boundary and needs deliberate consent and threat review.
- The location client starts continuous geolocation watching and writes coordinates, accuracy, name, and timestamps. The current source review did not establish a tested stop-sharing/cleanup lifecycle.

**Decision:** hold the project out of active promotion. Confirm the actual deployed Firebase rules in the Firebase console; do not assume the checked-in JSON is identical to deployed rules. Add a README, automated rules tests, a documented consent/stop-sharing flow, and sanitized demo data only after the security review.

#### Richardsyops portfolio website
- The public portfolio repository is merged to `main`; local automated tests passed 10/10 and JavaScript syntax validation passed.
- The user manually confirmed the redesigned local site, terminal interactions, and theme switching without errors.
- GitHub Actions passed on the merge commit.
- The public site currently contains four project-directory entries and four project case-study routes. Family Location Tracker is intentionally held out; the internal case-study notes contain a fifth, non-public entry.
- PR #4's original description says five project case-study pages; that count does not match the current public repository tree.
- PR #6 corrects the Nkiru's Kitchen description so the public portfolio does not claim the unmerged multi-page revision as current functionality. PR #6 CI passed; local browser review is pending.
- The live deployed site and the full mobile/keyboard/accessibility matrix have not been explicitly confirmed in this audit.

**Decision:** the portfolio foundation is in place. Do not redesign it again; prioritize evidence and the accuracy of the case studies.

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
