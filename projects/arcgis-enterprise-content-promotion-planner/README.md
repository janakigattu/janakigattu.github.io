# ArcGIS Enterprise Content Promotion Planner

The map looks right in DEV. In PROD it breaks, because the service URL still points at DEV.

This planner takes up to three content sets and returns the promotion method, the order to move them in, a readiness score out of 100, and the build effort in person-days. It runs entirely in the browser: no backend, no API key, no account, nothing you type is sent or stored.

## What it does

- **Recommends the method.** Export and import group content when item IDs must stay the same, clone_items in the ArcGIS API for Python when the release repeats or the target is ArcGIS Online, distributed collaboration for an ongoing sync, manual rebuild when nothing else fits.
- **Scores the promotion.** Sets defined, the environment path, method fit, URL and ID handling, the 10.8.1 version floor, and five ready checks add up to 100. 75 or higher is Ready to promote, 50 to 74 is Fix the gaps first, below 50 is Do not promote yet.
- **Orders the move.** Services and hosted layers first, then web maps, then web apps, then dashboards and notebooks, with groups and sharing set last.
- **Names the real risks.** DEV straight to PROD, hosted feature layers moved by export and import, URLs that differ with no URL map, clone_items creating new IDs when IDs must stay the same, and a federated service that needs re-registering in the target.
- **Sizes the work.** Effort in person-days by method and item count, with open checks, URL fixes, and the hosted layer workaround priced in, plus a printable checklist.

## How to run it

Open `index.html` in any browser. Pick a preset (small team DEV to TEST, typical release TEST to PROD, risky jump DEV to PROD) or fill in your own promotion and press Plan my promotion.

## Sources

- Esri blog, "Moving content across tiered ArcGIS Enterprise environments" (Hilary Curtis and Kenyon Wilker): https://www.esri.com/arcgis-blog/products/arcgis-enterprise/administration/moving-content-across-tiered-arcgis-enterprise-environments/
- Esri Community, "Enterprise Migration Dev to Test to Prod" (on the feature layer export problem and the URL fix): https://community.esri.com/t5/arcgis-enterprise-questions/enterprise-migration-dev-to-test-to-prod-10-8-1/td-p/1084042

Effort and score figures are planning rules from practice, not Esri numbers.

## Talk to Janaki about the promotion

Send the source and target environments, the sets, and the readiness score to gjanaki360@gmail.com, and she will tell you which method fits and what to fix first. Or book a session and plan the release together: https://www.linkedin.com/in/janaki-gis-enterprise
