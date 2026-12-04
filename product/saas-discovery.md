# SaaS Product Discovery — Working Hypothesis

## Decision
Do not start coding a SaaS yet. Start with customer discovery.

The strongest first hypothesis is a lightweight coordination tool for small student associations, clubs, and community groups that currently manage attendance, dues, announcements, and event participation through scattered WhatsApp messages and spreadsheets.

This direction is grounded in workflow exposure, not validated market demand.

## Problem hypothesis
Group coordinators may struggle to:
- Know who has paid and what remains outstanding.
- Track attendance across meetings or events.
- Send clear announcements and reminders.
- Keep records when coordinators change.
- Produce simple summaries without manually reconciling chats and spreadsheets.

## Initial customer
Start narrowly: student association executives or small campus organizations in Nigeria. Do not target every small business or every community at once.

## Proposed MVP
A mobile-friendly web app with:
1. Group creation and coordinator access.
2. Member list with basic contact details.
3. Dues/payment status tracking (manual recording only at first; no payment custody).
4. Event attendance register.
5. Announcement feed and exportable reports.
6. CSV export and basic audit history.

Do not build automated payment processing, complex chat, AI features, or a mobile app in version one.

## Why this may be worth testing
- The workflow is familiar and easy to observe.
- A prototype can be built with a small feature set.
- The first version can avoid handling money directly.
- The value can be measured through time saved, fewer record errors, and easier handovers.

## Risks and competing alternatives
- WhatsApp plus Google Forms/Sheets may already be good enough.
- Executives may not want another app to maintain.
- Willingness to pay may be low or seasonal.
- Dues records can be sensitive and require access control.
- Organizations may change leadership frequently.

## Validation plan
### Step 1 — Interview 10 coordinators
Ask about the last time they collected dues or tracked attendance. Ask what happened, how they handled it, what went wrong, and how much time it took. Do not pitch the product first.

### Step 2 — Observe existing workflows
With permission, inspect an anonymized example of their current spreadsheet or process. Do not collect member personal data unnecessarily.

### Step 3 — Measure pain
Record number of members managed, frequency of events and collections, time spent reconciling records, number of errors or disputes, existing tools and limitations, and whether the group has a budget and who approves spending.

### Step 4 — Test willingness to adopt
Show a clickable prototype or simple mockup. Ask whether they would use it for the next real event. A compliment is not validation; a real commitment to pilot is stronger evidence.

### Step 5 — Go / no-go criteria
Proceed only if at least 5 of 10 interviewees independently describe a recurring problem, at least 3 agree to pilot a prototype, and at least 2 identify a realistic budget or payment path. These are internal decision thresholds, not market statistics.

## Privacy and security requirements
- Collect the minimum member data needed.
- Restrict coordinator access.
- Never store payment card or bank credentials.
- Record who changed a payment status.
- Provide export and deletion paths.
- Use secure authentication and server-side authorization before real deployment.

## First build milestone
Only after interviews: build a single-group prototype with member list, attendance, manual dues status, and CSV export. Test it with one organization before adding more features.
