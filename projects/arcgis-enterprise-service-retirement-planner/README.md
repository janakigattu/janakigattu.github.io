# ArcGIS Enterprise Service Retirement Planner

Every deployment has a service nobody dares to delete. It sits there for years, and the day somebody finally deletes it, a dashboard goes blank.

## What it does

Say what the service is, who uses it, and what depends on it, and get:

- A retirement readiness score out of 100, with a verdict: Ready to retire it (75+), Retire it in stages (50-74), Do not delete it yet (25-49), or Leave it running, find out who uses it first (below 25)
- The blast radius: how many dependent items would break, and how many requests a day would fail if it were deleted today
- A table of what depends on it, with what to do with each kind: web maps, apps and Dashboards, dependent views and tile layers, external consumers
- The gaps to close, each with the fix and the effort in person-days
- A four-phase retirement plan (Find everything that uses it, Archive and stage the replacement, Stop it and watch, Delete it and log it) sized to the effort, with weeks for one person and a team of two
- A ten-item printable checklist, plus the eight retirement steps in order from Esri documentation

Two verdict caps keep the score honest: a service used in the last 30 days, with no replacement tested, cannot reach Ready to retire it, and a service with dependent views or tile layers that have not been handled cannot reach Ready to retire it either. Three presets: County, old parcels service, unused two years (100, Ready to retire it, no dependents, 0 person-days); City, roads service, still used every week (49, Do not delete it yet, 10 dependent items, 1,200 requests a day, 6 gaps, 8.0 person-days); Department, hosted layer nobody can place (0, Leave it running, find out who uses it first, 6 dependent items, 800 requests a day, 13 gaps, 15.5 person-days).

## How to run it

Open `index.html` in any browser. No backend, no API key, no account. Nothing you type is sent anywhere or stored anywhere.

## Sources

- Esri, "Delete a service, ArcGIS Server" (https://enterprise.arcgis.com/en/server/11.3/publish-services/windows/deleting-a-service.htm)
- Esri, "Layer item management, Portal for ArcGIS" (https://enterprise.arcgis.com/en/portal/11.5/use/manage-hosted-layers.htm)
- Prior and next steps on this site: the Portal Content Cleanup Planner finds the stale items, the webgisdr Backup and Recovery Planner is the rollback, the ArcGIS Monitor Deployment Planner watches the usage, the ArcGIS Enterprise Log Triage Tool reads the logs, and the Enterprise GIS Governance Scorecard scores the governance around all of it
- Scoring weights, verdict bands, and effort estimates are planning rules from practice, not Esri numbers.

## Next step

Email Janaki with the service name, the blast radius, and the score: [gjanaki360@gmail.com](mailto:gjanaki360@gmail.com?subject=Service%20retirement%20plan%20for%20my%20ArcGIS%20Enterprise). Or book a session: [janakigattu.github.io](https://janakigattu.github.io/).
