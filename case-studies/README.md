# Selected engineering case studies

[Portfolio](../README.md) · [Italiano](README.it.md)

These case studies distinguish visible evidence, documented implementation areas and proposed verification. They do not claim customer testimonials, measured savings, completed audits or production performance without evidence.

## Responsive website

**I Rapaci di Eddy** · [Public website](https://irapacidieddy.com/)

**Problem:** present an organization's activities, visual content and contact information in a clear, navigable website.

**Solution:** a multi-page HTML, CSS, JavaScript website with responsive layouts, navigation, galleries and content sections.

**Evidence:** the public site provides an inspectable result. Source access and a fresh cross-browser, accessibility and performance audit are not claimed here.

**Acceptance criteria for future maintenance:** navigation works on desktop and mobile; important content remains readable; media loads without obstructing navigation; contact paths are clear. Results should be measured and recorded before making performance claims.

**Reported stack** · Frontend — HTML, CSS, JavaScript. Source code unverified.

**Proposed walkthrough** · From the home page, find the gallery, visit the video section and return to contact information. Repeat on a phone. Record navigation failures and overflowing media. This check is pending.

[Home](../site-home.png) · [Breeding](../site-breeding.png) · [Video](../site-video.png)

## Business management system

**Gestionale Porto** · [Try the demo](https://ninthslate.it/en/products.html#gestionale-porto)

A planner needs coverage from 14:00 to 18:00. Checking time alone could assign the shift to an unqualified team. The demo checks both availability and qualifications and explains why a choice fails.

**Reported application stack** · Frontend — HTML, CSS, JavaScript · Backend — Python, FastAPI, Jinja2 · Data — JSON.

**Try it** · Select each team in turn. Only B meets both requirements.

**Observed on 1 January 2027** · English and Italian demos with fictional data. Screenshots show the Italian interface.

- [A · No coverage from 16:00 to 18:00](images/porto-a.jpg)
- [C · Available but unqualified](images/porto-c.jpg)
- [B · All four hours covered](images/porto-b.jpg)

**Pending in the private app** · Shift conflicts, access control and saved assignments.

## Productivity application

**Remember** · [Try the demo](https://ninthslate.it/en/products.html#remember)

A meeting shortly after midnight may need a reminder the evening before. The demo subtracts the lead time and displays the reminder day so that the time is unambiguous.

**Verified application repository stack** · Frontend — React, TypeScript · Build — Vite · Backend and data — Supabase · Mobile — Capacitor.

**Try it** · Keep the lead time at 30 minutes and move the meeting from 09:30 to 00:15.

**Observed on 1 January 2027** · English and Italian demos with fictional data. Screenshots show the Italian interface.

- [09:30 → 09:00 on the same day](images/remember-day.jpg)
- [00:15 → 23:45 on the previous day](images/remember-night.jpg)

**Pending in the private app** · Device notifications, daylight saving transitions and account isolation. The demo sends no notifications.

