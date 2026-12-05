# ArcGIS Business Analyst Project Planner

**A shop that opens on a hunch closes on the numbers.**

A working single-file web app that plans an ArcGIS Business Analyst project: name the decision, draw the trade area, pick the data, and get a readiness score out of 100, the analysis design, the gaps to close, a phased plan in person-days, and a printable checklist. Runs entirely in the browser. No backend, no API key, no account. Nothing you type leaves the page.

## What it does

- Three sample projects: a grocery chain site selection that is ready, a public library branch that is half built, and a market question with no site yet, from scratch. Pick one, then change any answer.
- Six sections: the job (the decision), the site and the trade area (site, trade area type, bands, candidate sites, competitors), the data (demographics, Tapestry, spending, Market Potential, business locations, traffic counts and daytime population), the analysis (suitability, void, threshold, Smart Map Search, own data), licence, outputs, and credits, and ten readiness checks in four groups.
- Output: a score out of 100 with a red, amber, or green verdict, the analysis design in plain language, the gaps to close heaviest first with person-day costs, a four-phase plan (Define it, Draw it, Analyse it, Share it), weeks for one person and for a team of two, and a ten-item printable checklist.
- Three honest caps: no licence named, Advanced analysis chosen on a Standard licence, or no site named each hold the verdict at "Close the gaps first" and say why, even when the score says ready.
- A five-step "How a Business Analyst project is built" section, from naming the decision to naming who answers when the decision maker asks what changed.

## Facts, grounded in Esri documentation

- Business Analyst Web App is Esri's location-based market intelligence application for market planning, site selection, and customer segmentation. The data browser holds more than 15,000 variables from over 170 countries.
- Two licence levels, Standard and Advanced. Since June 2025, any ArcGIS Online user with a Creator user type or above has Business Analyst Web App Standard included. Advanced adds suitability, void, and threshold analysis, custom reports and infographic templates, custom data, and sharing to StoryMaps and Dashboards. A 21 day free trial is available.
- Trade areas are rings (1, 3, and 5 miles), drive time (5, 10, and 15 minutes), walk time (5, 10, and 15 minutes), or threshold areas that meet a population or income minimum.
- Demographics come with current year data and five year projections. Market Potential holds more than 2,000 variables in 35 categories. Tapestry is the lifestyle segmentation: 67 segments in 14 LifeMode groups. The classic Tapestry Segmentation system and its 2024 dataset were retired in June 2026; users move to the new ArcGIS Tapestry dataset.
- Drive times, reports, and infographics consume ArcGIS Online credits. The Web App shows a credit estimate before you run them, so the cost is known before the run, not after.
- Smart Map Search finds the areas that meet criteria such as income level or population size. Suitability analysis ranks and scores candidate sites on weighted criteria. Void analysis names the gaps in service compared to the competitors.

Sources are cited on the page. The scoring weights, the verdict bands, and the day rates are planning rules from practice, not vendor numbers, and the page says so.

## How to run it

Open `index.html` in any browser. No build step, no server, no key. Press "Plan my market analysis" to score the answers, "Clear all" to start over, "Print" for the plan and checklist.

## Tests

`test-arcgis-business-analyst-project-planner.js` in `projects/` extracts the page script and asserts the three presets, the zero-input case, all three caps and their priority, and the six verdict band edges, plus a DOM-stub render test for all three presets. Run it with `node test-arcgis-business-analyst-project-planner.js`.

## Talk to Janaki about your market analysis

Email [gjanaki360@gmail.com](mailto:gjanaki360@gmail.com) with the decision, the trade area, and the score, or [book a session](mailto:gjanaki360@gmail.com?subject=ArcGIS%20Business%20Analyst) to plan it together.
