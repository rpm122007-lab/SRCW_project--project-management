# SRCW Final-Year Project Monitoring Portal

**Department of B.Sc. Computer Science | Academic Year 2026–2027 (Sixth Semester)**
- **Project Completion Deadline:** 28 February 2027
- **Final Project Demonstration:** 1 March 2027

## Overview
A complete, secure, role-based web portal managing individual final-year student projects from topic registration to final demonstration. Built strictly in accordance with the official **SRCW Final-Year Project Monitoring Portal Guidelines**, supporting both:
1. **Google Apps Script + Google Sheets + Google Drive + Google Docs + Gmail** (`gas/`) for institutional Google Workspace (`@srcw.ac.in`) deployment.
2. **Local Node.js Mirror Server (`local-server/`)** providing the full interactive portal on `http://localhost:3000` with persistent 14-table storage, cryptographically signed `HttpOnly` session cookies, server-side RBAC, private file uploads, immutable A4 PDF generation, and automated test verification.

## Directory Structure
- `frontend/` — Responsive HTML, CSS, and JavaScript dashboards for all 5 roles (Student, Faculty Guide, HoD, Dean, Administrator) + Section 4.1 Auth PoC.
- `gas/` — Production Google Apps Script project (`appsscript.json`, `00_Config.gs` .. `15_TestRunner.gs`, `AuthPoC.html`).
- `local-server/` — Local Node.js HTTP/REST mirror of the Apps Script backend (`server.js`, `db.js`, `auth.js`, `rbac.js`, `calendar.js`, `pdf-generator.js`, `notifications.js`).
- `tests/` — Automated integration & security test suite (`run-tests.js`) verifying `AUTH-01..04`, `SEC-01..03`, `DATA-01..02`, `FILE-01..03`, `PDF-01..02`, `MAIL-01`, `DASH-01..02`.
- `docs/` — SRS, System Design, Beginner-Friendly Setup & Deployment Guide, Test Report, and Role User Manuals.

## Quick Start (Localhost)
```bash
npm install
npm test
npm start
```
Then open `http://localhost:3000` in your browser.

## Roles & Synthetic Test Accounts
| Role | Synthetic Email | Access Scope |
| :--- | :--- | :--- |
| Student | `student1.test@srcw.ac.in` .. `student4.test@srcw.ac.in` | Own profile, proposal, weekly updates, milestones, uploads, Review PDFs |
| Faculty Guide | `guide1.test@srcw.ac.in`, `guide2.test@srcw.ac.in` | Allotted students only; review form, milestone/proposal approval, CSV export |
| HoD | `hod.cs.test@srcw.ac.in` | Full B.Sc. CS department monitoring, guide allotments, schedule, reports |
| Dean | `dean.test@srcw.ac.in` | Strictly read-only consolidated department dashboard & authorised exports |
| Administrator | `admin.test@srcw.ac.in` | Users/roles, settings, notification triggers, backups, audit logs (no impersonation) |
