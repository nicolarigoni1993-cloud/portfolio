# Selected engineering case studies

[Portfolio](../README.md) · [Italiano](README.it.md)

These case studies distinguish visible evidence, documented implementation areas and proposed verification. They do not claim customer testimonials, measured savings, completed audits or production performance without evidence.

## Responsive website

**I Rapaci di Eddy** · [Public website](https://irapacidieddy.com/)

**Problem:** present an organization's activities, visual content and contact information in a clear, navigable website.

**Solution:** a multi-page HTML/CSS/JavaScript website with responsive layouts, navigation, galleries and content sections.

**Evidence:** the public site provides an inspectable result. Source access and a fresh cross-browser, accessibility and performance audit are not claimed here.

**Acceptance criteria for future maintenance:** navigation works on desktop and mobile; important content remains readable; media loads without obstructing navigation; contact paths are clear. Results should be measured and recorded before making performance claims.

## Business management system

**Problem:** consolidate fragmented operational planning into a browser-based workflow for scheduling, availability, training and qualification monitoring.

**Solution:** Python/FastAPI backend, rendered web interfaces, structured data and calendar-oriented processes. Dashboards and internal forms support daily operations.

**Evidence:** private/internal project. This is a documented engineering summary, not a public runtime demonstration. No employer or operational records are disclosed.

**Illustrative workflow (not a screenshot):** choose a date → review synthetic availability → assign a fictional resource → validate the result → review the daily plan.

**Verification plan:** create isolated fictional records; exercise create/edit/filter flows, calendar boundaries and conflicting assignments; check authorization and persistence; record expected vs actual results. Do not connect a public demonstration to operational data.

## Productivity application

**Problem:** bring reminders, notes, events, shift organization and personal finance into a coherent responsive application.

**Solution:** React/TypeScript with Vite, local persistence helpers, Supabase-backed application components and a Capacitor mobile layer. The private implementation includes user-scoped storage utilities and notification-related modules.

**Evidence:** private implementation and previously documented product scope. Runtime account isolation, device notification behavior and production readiness require dedicated verification. No personal records are shown.

**Illustrative workflow (not a screenshot):** add a fictional event → consult a calendar → record a synthetic shift → inspect a summary → verify persistence.

**Verification plan:** check create/edit/delete workflows, date boundaries, totals, reload behavior, account isolation and mobile layout in an isolated environment. Record screenshots with synthetic data only.

## Evidence standard

Every future public demo must use invented data, be isolated from production, and avoid credentials, personal information and unlicensed assets. Label a prototype as a prototype and separate planned tests from executed tests. Private code can remain private while public case studies describe the problem, architecture and test approach.
