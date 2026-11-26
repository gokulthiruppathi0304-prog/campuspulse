# CampusPulse

A locally runnable CampusPulse demo for Rathinam Technical Campus. The current build is a responsive, browser-based prototype: reports, assignments, status changes, and activity persist in that browser with `localStorage`.

## Run

- Install: no install needed (the UI uses HTML, CSS, and vanilla JavaScript).
- Start: `python3 -m http.server 8000 --directory frontend`
- Open: http://localhost:8000
- Reset demo: `python3 reset_demo.py`

Demo view: Riya Kumar, Campus Admin. The UI includes seeded demo issues; there is no password prompt in this prototype.

## What is included

Dashboard, status counts and pipeline, ticket filters and search, ticket creation, keyword-based intake suggestions, open-ticket duplicate warning, assignment and status workflow, required resolution note, activity timeline, ledger presentation, campus hotspot panel, workload cards, rule feed, guided demo, reset action, responsive layout, and Ctrl/Cmd+K ticket search.

## Routes and business rules

This prototype does not include a backend or HTTP API yet. The requested API and server-enforced rules are not implemented. The views demonstrate the intended paths: R1 valid report, R2 duplicate warning, R4 admin assignment, R6 role access, R7 valid status transition, and R8 required resolution note. These client-side behaviors are for demonstration only and are not security controls.

## Data and limitations

The UI persists its sample tickets and activity in browser local storage. Data is not shared between browsers, users, or devices. Authentication, role enforcement, SQLite, uploads, true hash-chained history, QR generation, server-side duplicate scoring, SLA calculation, and executable API tests still need a backend. The ledger badge is a visual demo and does not perform cryptographic verification. The displayed average resolution time is a sample figure, not calculated from stored timestamps.
