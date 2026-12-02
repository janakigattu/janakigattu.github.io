# AI Assistant ArcGIS Enterprise Integration Planner

The assistants are ready. The question is whether your Enterprise deployment is ready for them.

## What it does

Say which Enterprise version you run, which of the twelve AI assistants your team wants, and what is already in place, and get the integration readiness score out of 100, the verdict, the availability table for every assistant at your version, the gaps to close, and a phased integration plan with a person-day estimate and a printable checklist.

## How it works

- **The deployment:** Enterprise version (11.0 to 12.0), deployment pattern (single machine, base, highly available), and whether the organisation has ArcGIS Online.
- **The assistants your team wants:** eight tick boxes covering all twelve assistants: Survey123, Business Analyst, Translation (generally available, no extra cost), Pro, Notebooks, Arcade, Item details (beta or preview), and the other five.
- **What is already in place:** twelve checks in three groups: data (5), admin (4), governance (3).
- **Score out of 100:** version 30, pattern 10, data 25, admin 20, governance 15.
- **Verdicts:** Ready to switch the assistants on at 75 and above, Switch on one assistant first at 50 to 74, Close the gaps first at 25 to 49, Not ready yet below 25.
- **Two caps keep the score honest:** below 12.0 the verdict caps at Switch on one assistant first, because Item details, the only assistant that runs inside Enterprise, needs 12.0. With no named admin owning the opt-in, the verdict caps at Close the gaps first, because nobody can switch anything on.
- **Effort:** 5 days to plan the upgrade to 12.0, 1 day per gap closed, split across four phases.

Three presets: Enterprise 12.0, ready (100, Ready to switch the assistants on, 0 gaps, 0 person-days); 11.5 department, halfway (60, Switch on one assistant first, 7 gaps, 11.0 person-days); 11.1, starting from scratch (10, Not ready yet, 13 gaps, 17.0 person-days).

## Facts it stands on

- Twelve AI assistants, from the verified facts in the AI Assistants in GIS Advisor on this site: three generally available at no extra cost (Survey123, Business Analyst, Translation), the rest in beta or preview including Pro, Notebooks, and Arcade, Item details only in Enterprise 12.0, and an administrator must opt in to AI features at the organisation level.
- Esri's What's new in AI assistants, June 2026, for the availability and the generally available list.
- The harness thinking from Janaki's Harness Engineering article (LinkedIn, 24 Nov 2026): build the harness around one small task, judge the pilot on a verifiable outcome.
- Score weights, verdict bands, and effort estimates are planning rules from practice, not Esri numbers, and the page says so.

## How to run it

Open `index.html` in a browser. No backend, no API key, no account. Nothing typed is sent or stored.

## Call to action

Email Janaki with your Enterprise version, the assistants your team wants, and the score: [gjanaki360@gmail.com](mailto:gjanaki360@gmail.com?subject=AI%20assistants%20in%20ArcGIS%20Enterprise%20for%20my%20team). Or book a session on the portfolio home page.
