# ArcGIS Dashboards Design Planner

A dashboard nobody opens is a report with a map on it. Most dashboards are built by adding elements until the screen is full, and nobody asks what question the viewer needs answered. This planner designs the dashboard around that question first: the purpose, the indicators, the refresh, the audience, and the layout, and gives you the design score, the element spec, and the plan to build it.

## What it does

Pick one of six dashboard purposes (operations status, executive briefing, public transparency, emergency and incident command, project tracking, environmental monitoring) and say how the dashboard is designed today: the indicators, the data freshness, the refresh intervals, the audience, the layout, the category selectors, the mobile check, and the Arcade data expressions. Tick ten readiness checks in four groups (Design, Data, Audience, Testing). You get:

- A design score out of 100, with the points shown for each area.
- A verdict: Ready to build, Fix the design first, Redesign the dashboard, or Start with the question.
- Two verdict caps that keep the score honest: no indicator with a named source caps the design at Redesign the dashboard, and no audience named caps it at Fix the design first.
- An element spec for the purpose: five elements on the first screen, each with the element type, what it shows, the source, and the refresh.
- The gaps to close, heaviest first, each with a fix and an effort figure in person-days.
- A four-phase plan sized to the effort, with weeks for one person and for a team of two.
- A ten-item printable checklist.

Three presets are included: an operations status dashboard that is fully designed (100, Ready to build), an executive briefing that is half built (51, Fix the design first), and a public transparency dashboard starting from scratch (5, Start with the question).

## How the score works

Indicators 20, data freshness 15, refresh intervals 15, audience 10, layout 10, category selectors 10, mobile check 5, data expressions 5, readiness checks 10. Indicators are worth the most points because a dashboard with no named number is a map with decoration, and only an indicator with a named source and a target earns the full 20. The refresh is worth the full 15 only when it is set on every live layer and data expression, because a dashboard does not refresh itself. A data expression is an Arcade expression that returns a FeatureSet, used when the layer alone cannot answer the question, and its refresh interval is set on the expression itself, not the layer. Data expression refresh intervals do not run on mobile views, so the phone check is its own scored item.

## Sources

Esri, Create a data expression, ArcGIS Dashboards documentation; Esri, Use advanced formatting, ArcGIS Dashboards documentation; Esri Community, Dashboards That Pop: Refresh Intervals; Esri, ArcGIS Dashboards: Designing Effective Dashboards. The Esri COTS app showcase builds the Dashboard pattern from live data, and the ArcGIS Monitor deployment planner covers the monitoring that feeds an operations dashboard.

## Run it

Open `index.html` in a browser. No backend, no API key, no account. Nothing you type leaves your browser.

## Contact

Email Janaki Gattu at gjanaki360@gmail.com with the dashboard purpose, the one question it must answer, and the score, or book a session at https://janakigattu.github.io/#book.
