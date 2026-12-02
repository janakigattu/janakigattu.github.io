# ArcGIS Enterprise Routing Service Planner

The closest facility answer is only as good as the streets behind it. Most routing projects fail on the network dataset, not the solver.

Say what streets data, solvers, and travel modes your team needs, and get a routing readiness score out of 100, the solver availability table, the travel modes table, the gaps to close with the fix and the effort for each, a four-phase plan, and a printable checklist.

## What it does

- Scores your routing readiness: streets data 25, network dataset 20, licence and platform 15, eight readiness checks 40.
- Names the verdict: Ready to publish routing services, Publish one solver first, Close the gaps first, or Not ready yet.
- Two verdict caps keep the score honest: no streets data caps at Close the gaps first, and no Network Analyst extension caps at Close the gaps first.
- Shows the solver availability table for the six solvers you tick. Route, closest facility, service area, and OD cost matrix publish as map services and geoprocessing services. Location-allocation and vehicle routing need geoprocessing services, so they are not available in a map service published from Pro.
- Shows the travel modes table: driving time needs speed attributes, driving distance needs a network, walking and trucking each carry a check against the streets data.
- When you have no streets data, it shows the ArcGIS Online alternative instead: a named user with the network analysis privilege, and the credit estimate for your daily requests at 0.5 credits per route.
- Three sample teams: County roads, ready (95, Ready to publish); City, halfway (61, Publish one solver first); Small team, starting from scratch (5, Not ready yet).

## Facts it stands on

- Standard routing services are the map and geoprocessing services that provide the out-of-the-box Network Analyst capability, published from a network dataset. From Enterprise 11, the Configure routing services dialog publishes the full set. On a stand-alone Server, the Publish Routing Services utility does the same.
- Your own routing services need an ArcGIS Server site with the Network Analyst extension enabled. Federating the site to the portal is recommended for full integration with Pro and Map Viewer.
- Location-allocation and vehicle routing operations are unavailable in a map service with network analysis capability published from Pro.
- ArcGIS Online routing services need a named user with the network analysis privilege and credits. No Network Analyst licence is needed in Pro to use them.
- The 0.5 credits per route planning rate comes from the ArcGIS Online Credit Estimator on this site.

## How to run it

Open `index.html` in any browser. No backend, no API key, no account. Nothing you type is sent anywhere or stored anywhere.

## Next step

Email Janaki with the solver you need, the requests a day, and the score: [gjanaki360@gmail.com](mailto:gjanaki360@gmail.com?subject=Routing%20service%20plan). Or [book a session](https://janakigattu.github.io/#book) and work through the streets data together.
