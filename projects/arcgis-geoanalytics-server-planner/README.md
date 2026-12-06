# ArcGIS GeoAnalytics Server Planner

Your biggest dataset is 40 million rows and the standard analysis tools give up long before that. This planner tells you whether your GeoAnalytics Server deployment is ready, and what to fix first.

## What it does

Pick the analysis (vehicle GPS tracks, sensor feeds, 311 calls, utility meter reads, incident history, environmental monitoring), say where it runs (Enterprise 11.x, older Enterprise, ArcGIS Online only, or nothing yet), and say how big the data is. Then answer twelve questions across four groups: platform (Portal, licence, spatiotemporal big data store), data (file share, time field, measured volume, test dataset), machines (separate store machine, open ports), and people (analyst access, named owner, pilot question).

You get a readiness score out of 100, a verdict (Ready to build, Close the gaps first, Plan it on paper first, or Start with the data, not the server), the six GeoAnalytics tools (Aggregate Points, Calculate Density, Find Hot Spots, Reconstruct Tracks, Summarize Within, Detect Incidents) with whether each one can actually run on your data, the machine count your volume needs (one machine to start, three past 10 million records, with the spatiotemporal store on as many machines), the gaps ranked heaviest first with the fix and the effort for each, a four-phase plan sized to the effort, and a ten-item printable checklist.

Two caps keep the score honest: ArcGIS Online only caps the verdict at Plan it on paper first, because GeoAnalytics is not available on ArcGIS Online; no licence and no big data store caps a Ready verdict at Close the gaps first.

Three presets are built in: a utility with 40 million meter reads (100, Ready to build), a county with 311 calls half built (65, Close the gaps first), and a city on ArcGIS Online only from scratch (5, Start with the data, not the server).

## How to run it

Open `index.html` in any browser. No backend, no API key, no account, nothing leaves your machine.

## Sources

Esri documentation on setting up ArcGIS GeoAnalytics Server (base deployment plus GeoAnalytics site plus spatiotemporal store; ports 2181, 7077, 9220, 9320), the Run a GeoAnalytics tool tutorial (big data file shares, the manifest, Aggregate Points on taxi data), the ArcGIS API for Python NYC taxi sample (24 million points; GeoAnalytics is Enterprise only, not on ArcGIS Online), and the 2020 Developer Summit deck (one or three machine sites; 16 GB minimum, 32 GB recommended per machine). Links are on the page. The weights, verdict bands, and day rates are planning rules from practice, not Esri numbers.

## Next step

Email Janaki with your score and the analysis your team keeps putting off: gjanaki360@gmail.com. Or book a session at https://janakigattu.github.io/.
