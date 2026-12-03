# Selected Project Case Studies

These summaries are written to be credible rather than promotional. They describe project intent and known implementation. Before publishing them on the public portfolio, add current screenshots, verify demo links, and test each project.

## 1. Multi-LLM Unified Workspace
**Problem being explored:** Working with multiple language-model providers can fragment conversations, configuration, and workflow.

**What it is:** A FastAPI-based application that brings model interactions into a shared workspace.

**Known implementation:** Python/FastAPI backend, SQLite persistence, OpenRouter integration, optional Tavily search, conversation sessions, history, uploads, and persona presets.

**Engineering work:** API integration, backend routing, persistence, frontend-to-backend communication, and handling user-generated content safely.

**Current caveat:** A quality-improvement branch adds safer Markdown rendering and session-title escaping. It still requires local runtime testing, authorization/data-isolation review, and end-to-end validation before being described as production-ready.

**Evidence to add:** Application screenshots, a short demo recording, supported-provider list, setup instructions, test results, and a clear explanation of API-key handling.

## 2. JAMB CBT Simulator
**Problem being explored:** Learners need a simple way to practise multiple subjects in an exam-like interface.

**What it is:** A browser-based CBT practice application with subject selection, timed practice, question navigation, answer selection, flagging, and review.

**Known implementation:** HTML, CSS, and JavaScript; 60 sample questions across English, Mathematics, Physics, and Chemistry; a 120-minute timer; browser-local candidate profiles; session-scoped attempt recovery; a tested scoring core; and a service worker that caches the app shell after the first successful online visit.

**Engineering work:** State management in the browser, timed interactions, question navigation, answer tracking, and result presentation.

**Current caveat:** The 400-point result is a normalized practice score, not official JAMB scoring. Candidate profiles are stored locally and are not secure authentication. The question bank and answer keys need academic review. Attempt recovery is limited to the same browser tab session, and offline use requires an initial successful load on HTTPS or localhost.

**Evidence to add:** Screenshots of setup, exam screen, flagged-question review, and result screen; test cases for full and zero scores; reviewed question/answer source.

## 3. Nkiru's Kitchen
**Problem being explored:** A food business needs a structured, attractive way to present its menu, story, gallery, and contact information.

**What it is:** A multi-page restaurant website concept.

**Known implementation:** Separate home, menu, story, gallery, and contact pages; shared CSS and JavaScript; menu data stored in JSON; client-side menu search and category filtering.

**Engineering work:** Multi-page navigation, reusable styling, structured menu data, responsive layout, and client-side filtering.

**Current caveat:** Menu items, prices, food imagery, and contact details are illustrative. The contact form displays a demo notice and does not send or store messages. No ordering, payment, or booking backend is implemented.

**Evidence to add:** Desktop and mobile screenshots, image attribution check, responsive navigation test, menu filter test, and real business details only if authorized.

## 4. Voidwalker Website
**Problem being explored:** A personal web presence should communicate identity and work while remaining usable on mobile and with a keyboard.

**What it is:** A multi-page personal website.

**Known implementation:** HTML, CSS, and JavaScript, responsive layout, mobile navigation, reveal effects, visible focus styles, and reduced-motion handling.

**Engineering work:** Responsive presentation, accessible navigation behavior, interaction states, and progressive enhancement.

**Current caveat:** The quality-improvement branch needs browser review across pages and devices. Verify all external links and the contact route before publishing.

**Evidence to add:** Screenshots of all pages, keyboard-navigation check, reduced-motion check, and mobile viewport review.

## 5. Family Location Tracker
**Problem being explored:** Family members may need a shared way to see approved members' location and basic safety status.

**What it is:** A location-sharing prototype with authentication and approval concepts, member visibility, and map navigation.

**Known implementation from project work:** Firebase services, browser geolocation, Leaflet map presentation, and device capability integrations.

**Engineering work:** Authentication flow, approval state, real-time data handling, geolocation permissions, and map interaction.

**Current caveat:** This is sensitive software. It must not be presented as a finished safety product. Consent, access control, data minimization, security rules, location accuracy, battery behavior, and failure handling require careful testing. Do not expose real family data or screenshots containing personal locations.

**Evidence to add:** Sanitized screenshots using fake accounts and coordinates, security-rule review, consent/permission flow tests, and documented limitations.

## Publishing checklist
- Confirm each project is still accessible and its default branch is correct.
- Run the project locally and test the core user journey.
- Capture fresh screenshots without personal or secret data.
- Verify the demo URL on a separate device/browser.
- Replace uncertain claims with precise limitations.
- Add a short What I learned section based on actual experience.
