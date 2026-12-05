# ArcGIS GeoBIM Integration Planner

The BIM model knows the building. The map knows the site. Until the two are linked, every question about a document starts with a search through folders.

A working single-file web app that plans an ArcGIS GeoBIM link between ArcGIS and Autodesk Forma (formerly Autodesk Construction Cloud) or BIM 360. Answer five questions about your two platforms, your models, and what the link has to do, and get a readiness score out of 100, the gaps to close with the fix and the effort for each, a six-phase plan, and an effort estimate in person-days with weeks for one person and a team of two.

## What it does

- Scores the link across six areas: ArcGIS platform (15), Autodesk platform (15), georeferencing (25), pilot project (10), use cases (15), readiness checks (20).
- Names the verdict: Ready to link (75+), Link the first project (50-74), Fix the foundations first (25-49), Start with the licences (below 25).
- Names the integration shape: one GeoBIM project, one Autodesk account, basemap in the project CRS, or the upgrade or setup that has to come first.
- Lists every gap with the fix and the effort in days, heaviest first, and the three fixes that matter most.
- Gives a six-phase plan (prepare the data, licences and access, create the project, link the account, configure the tools, build the app and hand over) and a ten-item printable checklist.
- Three presets: Small municipal building (95, Ready to link), Infrastructure corridor (71, Link the first project), Large multi-project program (0, Start with the licences).

## Facts it is built on

- ArcGIS GeoBIM links AEC information in Autodesk Forma with geospatial data in ArcGIS. A Creator user type or above creates a GeoBIM project; Contributor and above can view and contribute.
- One Autodesk account per GeoBIM project. The account is authorised in Autodesk Platform Services and needs admin access.
- The basemap chosen at creation sets the project coordinate system, so the project address and the WKID are agreed with the BIM team first.
- Viewing and contributing to a GeoBIM project in ArcGIS Enterprise needs 11.4 or later.
- The tools Locate Engineering Documents and Create BIM Project Boundaries georeference the documents, issues, and project boundaries, and the November 2026 update adds native Experience Builder apps on the Nexus template.
- Effort figures, scoring weights, and verdict bands are planning rules from practice, not Esri numbers, and the page says so.

## How to run it

Open `index.html` in any browser. No backend, no API key, no account. Nothing typed is sent or stored anywhere. Print button prints the plan and checklist.

## Sources

- Esri, An Introduction to ArcGIS GeoBIM: https://storymaps.arcgis.com/stories/a110889492bf49d79839dd34eccd45fd
- Esri, Create Your First ArcGIS GeoBIM Project: https://storymaps.arcgis.com/stories/25d2c00a4a0b43008af81c717d1046b0
- Esri documentation, Create a project account, ArcGIS GeoBIM: https://doc.arcgis.com/en/geobim/11.3/create/create-an-account-for-your-project.htm
- Esri documentation, Configure ArcGIS GeoBIM tools: https://doc.arcgis.com/en/geobim/11.2/create/configure-geobim-tools.htm
- Esri, What's New with ArcGIS GeoBIM in ArcGIS Online, November 2026: https://www.esri.com/arcgis-blog/products/geobim/announcements/whats-new-with-arcgis-geobim-in-arcgis-online-november-2026

## Next step

Email Janaki with your platforms, your model count, and your score, and she will scope the link around them: gjanaki360@gmail.com. Or book a session at https://janakigattu.github.io/.
