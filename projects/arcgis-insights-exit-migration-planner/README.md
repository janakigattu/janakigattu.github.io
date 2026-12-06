# ArcGIS Insights Exit and Migration Planner

ArcGIS Insights retires in June 2026, and anything that existed only in Insights goes with it. This planner tells a team what to save, in what order, before the deadline.

## What it does

Pick what the pages do and where Insights runs, count the workbooks, the shared pages, and the Insights-only datasets, then answer twelve questions across four groups: inventory, data, replacement, and readiness. You get a readiness score out of 100 with a verdict (Ready to exit, Exit with gaps, Plan the exit first, Start with the inventory), an export list built from your counts, one replacement per use case, the gaps ranked heaviest first with the fix and the effort for each, a four-phase plan sized to the effort, and a ten-item printable checklist.

Two caps keep the score honest. A deployment already on ArcGIS Enterprise 12.0 caps the verdict at Start with the inventory, because Insights is already gone there and unexported data is permanently lost. No workbook inventory caps a Ready verdict at Exit with gaps.

Three presets show how it works: a small tidy team on ArcGIS Online (100, Ready to exit, 0 gaps), a county on Enterprise 11.4, half done (63, Exit with gaps, 7 gaps, 10.4 days), and a team already on 12.0 with no inventory (12, Start with the inventory, 13 gaps, 21 days).

## The facts it rests on

- ArcGIS Insights retires in June 2026. ArcGIS Online access ends with the Q2 2026 update. Enterprise access ends at 12.0. Insights is deprecated at Enterprise 11.5 and retired at 12.0, and the last Enterprise release was Q2 2025.
- Orange dataset icons are the ones in danger: they were created by Insights and will cease to exist when the app is removed. They must be exported or shared to the portal.
- Feature layers, uploaded files, and database tables that exist elsewhere are safe. Result layers stored in a database as queries still have to be shared or exported.
- Only feature layers can be exported, and only by the owner, an admin, or someone the owner shared them with, export enabled. Export formats are shapefile, CSV, and GeoJSON, delivered as a zip.
- A shared page is a snapshot of the data at share time. Individual cards cannot be shared. Viewers open shared pages without an Insights licence.
- There is no one-to-one migration. Esri names Dashboards and Power BI for recreating Insights pages; the planner maps each use case to its replacement.

Sources are cited on the page: Esri's "Plan Your ArcGIS Insights Migration" blog, the Esri Support life cycle page, the ArcGIS Enterprise deprecations table, and the Insights licensing and FAQ documentation.

## How to run it

Open `index.html` in a browser. No backend, no API key, no account. Nothing you type is sent or stored. The weights, verdict bands, and day rates are planning rules from practice, not Esri numbers.

## Work with Janaki

The workbooks do not move themselves, and the orange datasets do not survive the retirement. Email Janaki at gjanaki360@gmail.com with your score and the workbook count, or book a session at https://janakigattu.github.io/ and she will scope the exit around them. LinkedIn: https://www.linkedin.com/in/janaki-gis-enterprise
