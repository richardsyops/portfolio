# Selected Project Case Studies — Internal Review Notes

These notes are an internal source-of-truth checklist, not a claim that every project is ready for public promotion. The public portfolio currently publishes four project entries and four case-study routes. Family Location Tracker is the fifth internal candidate and remains deliberately held out pending a security and privacy review.

Before publishing or strengthening any case study, add current screenshots, verify demo links, and test the project. Distinguish current default-branch behavior from features that exist only on an unmerged review branch.

## 1. Multi-LLM Unified Workspace

**Problem being explored:** Working with multiple language-model providers can fragment conversations, configuration, and workflow.

**What it is:** A FastAPI-based application that brings model interactions into a shared workspace.

**Known implementation on main:** Python/FastAPI backend, SQLite persistence, OpenRouter integration, optional Tavily search, conversation sessions, history, and text/Markdown/JSON/CSV upload context.

**Open review work:** PR #2 adds a 1 MiB upload cap, keeps uploaded and web-search context in an untrusted user-context message rather than a system message, corrects over-aggressive text sanitization, adds tests, and introduces CI. Its latest GitHub Actions run passed.

**Engineering work:** API integration, backend routing, persistence, frontend-to-backend communication, provider fallback, and handling user-generated content.

**Current caveat:** Authentication and per-user session isolation are not implemented. Keep the service local-only. Do not claim production readiness or secure multi-user support. A live provider smoke test and security review remain necessary.

**Evidence to add:** Application screenshots, a short demo recording, supported-provider list, clean setup test, test results, and a clear explanation of API-key handling.

## 2. JAMB CBT Simulator

**Problem being explored:** Learners need a simple way to practise multiple subjects in an exam-like interface.

**What it is:** A browser-based CBT practice application with subject selection, timed practice, question navigation, answer selection, flagging, and review.

**Known implementation on main:** HTML, CSS, and JavaScript; 60 sample questions across English, Mathematics, Physics, and Chemistry; a 120-minute timer; browser-local candidate profiles; and a practice-result flow.

**Open review work:** PR #3 adds a tested scoring/attempt-state core, validated attempt restoration, same-tab session recovery, and service-worker caching of the app shell after the first successful online load. Its latest GitHub Actions run passed.

**Engineering work:** State management in the browser, timed interactions, question navigation, answer tracking, attempt recovery, and result presentation.

**Current caveat:** This is not an official JAMB platform. Candidate profiles are local convenience records, not secure authentication. The question bank and answer keys need academic review. Attempt recovery is limited to the same browser tab session, and offline use requires an initial successful load on HTTPS or localhost. The normalized score is a practice score, not official JAMB scoring.

**Evidence to add:** Screenshots of setup, exam screen, flagged-question review, and result screen; tests for full and zero scores; reviewed question/answer source.

## 3. Nkiru's Kitchen

**Problem being explored:** A restaurant concept needs a structured, attractive way to present its menu and key information.

**What it is on main:** A responsive single-page restaurant landing-page concept inspired by Nigerian food culture and Adire visual patterns, with menu category filtering and a demonstration order interaction.

**Open review work:** PR #3 adds separate Home, Menu, Story, Contact, and Order pages; menu search/filtering; a browser-local basket; quantity safeguards; a copyable order summary; and browser-side content safeguards. Its latest GitHub Actions run passed.

**Engineering work:** Visual identity, responsive layout, structured menu data, interaction design, browser storage, and accessible navigation.

**Current caveat:** Nkiru's Kitchen is fictional. Menu items, prices, images, and business details are sample content. No backend, payment processing, delivery integration, or real order submission exists. Remote image licensing/attribution needs review before commercial reuse.

**Evidence to add:** Desktop and mobile screenshots, image attribution check, responsive navigation test, menu filter test, basket boundary tests, and visible demo disclaimers.

## 4. Voidwalker Website

**Problem being explored:** A personal web presence should communicate identity and work while remaining usable on mobile and with a keyboard.

**What it is:** A six-page personal website covering Home, About, Skills, Projects, Services, and Contact.

**Known implementation on main:** HTML, CSS, and JavaScript with shared styling and navigation. The current README warns that some project cards still contain placeholder links and that contact behavior should not be assumed to work.

**Open review work:** PR #2 fixes the shared JavaScript path, improves keyboard/Escape-aware mobile navigation, removes fake contact behavior, replaces placeholder links, removes unsupported skill percentages, and adds quality checks. Its latest GitHub Actions run passed.

**Engineering work:** Responsive presentation, multi-page structure, navigation behavior, interaction states, and progressive enhancement.

**Current caveat:** The review branch is not yet merged. Manually test all six pages, mobile navigation, keyboard navigation, Escape behavior, reduced motion, and every external link before promotion.

**Evidence to add:** Screenshots of all pages, keyboard-navigation check, reduced-motion check, and mobile viewport review.

## 5. Family Location Tracker — HOLD

**Problem being explored:** Family members may need a shared way to see approved members' location and basic safety status.

**What it is:** A location-sharing prototype with authentication and approval concepts, member visibility, and map navigation.

**Known implementation:** Firebase services, browser geolocation, Leaflet map presentation, and device capability integrations.

**Engineering work:** Authentication flow, approval state, real-time data handling, geolocation permissions, and map interaction.

**Current caveat:** This is sensitive software and must not be presented as a finished safety product. The linked repository currently has no root README, visible automated test suite, or GitHub Actions workflow. Its checked-in Realtime Database rules still contain the literal `PASTE_ADMIN_UID_HERE` in admin-only conditions. If deployed unchanged, the approval workflow will not function as intended. The actual deployed rules must be checked in Firebase Console; repository files alone do not prove deployed configuration. Consent, access control, data minimization, location accuracy, battery behavior, stop-sharing, and failure handling require careful testing.

**Evidence to add only after review:** Sanitized screenshots using fake accounts and coordinates, security-rule tests, consent/permission/stop-sharing tests, and documented limitations. Never use real family data or real location screenshots.

## Publishing checklist

- Confirm each project is still accessible and its default branch is correct.
- Distinguish features on main from features in open pull requests.
- Run the project locally and test the core user journey.
- Capture fresh screenshots without personal or secret data.
- Verify the demo URL on a separate device/browser.
- Replace uncertain claims with precise limitations.
- Add a short What I learned section based on actual experience.
