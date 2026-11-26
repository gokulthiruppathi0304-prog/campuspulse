# CampusPulse build report

## What we built
A responsive campus issue-tracking prototype with dashboard, ticket creation and list, filters, status workflow, activity feed, hotspot map, workload cards, trust-ledger presentation, rule feed, and demo mode.

## Roles and permissions
The screen is currently presented as the Admin view. Reporter and technician views with server-enforced permissions are not implemented.

## Data model
The browser demo stores ticket and activity objects in localStorage. No database schema is connected.

## Ticket workflow
Open → Assigned → In Progress → Resolved. The front-end provides assignment, start-work, and resolution actions. Resolution requires a note prompt. These rules are client-side only.

## Dashboard metrics
Open, Assigned, In Progress, and Resolved counts are derived from browser ticket status. Average resolution time is a visual sample value (4h 20m), not a computed metric.

## Methods and decisions
Vanilla HTML, CSS, and JavaScript keep the prototype install-free and easy to run offline. A backend was not completed because the environment could not reach the package registry and did not have FastAPI, Uvicorn, bcrypt, or pytest installed. Hash-chain presentation is visual only; no claim of tamper detection is made.

## Results
No automated test suite was executed. The app has not been independently verified against the requested T1–T14 scenarios.

## Team work
Owners: [add names]. Planned vs actual: [fill in]. Dead end: installing the requested Python web stack was blocked by unavailable network access.

## Limitations and next steps
Implement a FastAPI/SQLite backend, password hashing and sessions, server-side role rules, append-only hash-linked history, attachment validation, accurate metric calculations, QR sheet, real judge tests, and shared persistence.

## How to run
`python3 -m http.server 8000 --directory frontend`, then visit http://localhost:8000. Restore sample tickets from Judge Mode → Reset demo data.

## Pre-submission checklist
- [x] Responsive UI and demo workflow views
- [x] Local ticket creation and browser persistence
- [ ] Server-side authorization and API
- [ ] SQLite schema, seed and reset
- [ ] T1–T14 executed and recorded
- [ ] Real ledger verification and upload validation
