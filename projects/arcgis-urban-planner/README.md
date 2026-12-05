# ArcGIS Urban Planner

**The council meeting is in six weeks. The zoning code is 400 pages, the parcels are in a spreadsheet, and nobody has seen what the plan actually looks like yet.**

A working single-file web app that plans an ArcGIS Urban model: name the plan, count the parcels, check the zoning data, and get a readiness score out of 100, the model design, the gaps to close, a phased plan in person-days, and a printable checklist. Runs entirely in the browser. No backend, no API key, no account. Nothing you type leaves the page.

## What it does

- Three sample models: a small city downtown plan that is ready, a county general plan that is half built, and a new town from a blank template, from scratch. Pick one, then change any answer.
- Five sections: the job (plan type), the model (platform, licence, template, parcels, zoning types, building types, projects), the data (the six load-order items), the plan (plans, scenarios, metrics, feedback, CityEngine), and ten readiness checks in four groups.
- Output: a score out of 100 with a red, amber, or green verdict, the model design in plain language, the gaps to close heaviest first with person-day costs, a four-phase plan (Prepare it, Model it, Plan it, Share it), weeks for one person and for a team of two, and a ten-item printable checklist.
- Three honest caps: no Urban licence, no parcels, or public feedback open on Enterprise 11.3 each hold the verdict at "Close the gaps first" and say why, even when the score says ready.
- A five-step "How an urban model is built" section, from reading the zoning code to naming who keeps the model current.

## Facts, grounded in Esri documentation

- Urban is a web-based 3D urban planning application: plans (five to fifty year developments), projects, scenarios, and indicators, with public feedback. CityEngine is the 3D mass modelling tool; Urban is the planning side.
- The Urban licence is included in the Professional Plus user type (as of June 2025). Without a licence, the model is read-only for the public.
- Create the model in ArcGIS Online from Content, Create app, Urban. Templates: Empty, USA (the default for a US city), Default, and regional partner templates. Template indicators are tied to their coordinate systems.
- Urban came to ArcGIS Enterprise at 11.3 (equivalent to the February 2024 Online release) and 11.5 matches the December 2024 Online release. Enterprise 11.3 has no example city, no Living Atlas data with the USA Default template, cannot copy urban models, plans, or projects, and has no public feedback or internal discussion.
- The load order, from the Prepare data documentation: zoning types before zoning boundaries, overlay types before overlay boundaries, land use types before land use boundaries, space use types before building types, project status types before projects, projects before future buildings.
- Space use types carry net area factor, floor height, and jobs per square metre. Zoning types carry allowed space uses and limits (coverage, floor area ratio, height, setbacks). Building types carry space uses in vertical order and a range of floors.
- The December 2024 release added the new metrics experience: graph authoring with undo and redo, operators including subtraction and division, and calculations from building and parcel measurements (footprint, gross floor area, height, parcel area). It also added the viewshed tool and projects from point feature layers.

Sources are cited on the page. The scoring weights, the verdict bands, and the day rates are planning rules from practice, not vendor numbers, and the page says so.

## How to run it

Open `index.html` in any browser. No build step, no server, no key. Press "Plan my urban model" to score the answers, "Clear all" to start over, "Print" for the plan and checklist.

## Tests

`test-arcgis-urban-planner.js` in `projects/` extracts the page script and asserts the three presets, the zero-input case, all three caps and their priority, and the six verdict band edges, plus a DOM-stub render test for all three presets. Run it with `node test-arcgis-urban-planner.js`.

## Talk to Janaki about your urban model

Email [gjanaki360@gmail.com](mailto:gjanaki360@gmail.com) with the plan type, the parcel count, and the score, or [book a session](mailto:gjanaki360@gmail.com?subject=ArcGIS%20Urban) to plan it together.
