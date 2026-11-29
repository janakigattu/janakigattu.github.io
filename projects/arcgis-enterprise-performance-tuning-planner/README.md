# ArcGIS Enterprise Performance Tuning Planner

The map takes twenty seconds to draw and everyone blames the server. Most slow maps are not a server problem: they are a layer that draws at every scale, a service with no instances warm, or data on the wrong side of the network. This planner finds which one it is, in order, and prices the fix.

## What it does

Pick the symptom (slow map draw, slow search, slow publishing, slow Portal sign-in, slow geoprocessing), describe the deployment (machines, cores, services, dedicated services, shared pool size, minimum instances), the map (cached or dynamic, layers, hosted feature layers, scale rendering, definition queries, symbology, indexes, joins, data location), and tick the five things you have measured. You get:

- A tuning score out of 100 (instances 25, map content 30, data 25, evidence 20) with a verdict: Tune the small wins, Tune in this order, or Measure first, then tune.
- A draw-time estimate now and after the fixes, in seconds.
- An instance recommendation: shared pool size per machine, warm minimum for the busiest service, and when dedicated instances earn their keep.
- The three fixes that matter most, every gap ranked by the points it is worth, a four-phase plan sized to the effort in person-days, and a ten-item printable checklist.

## How it works

Single self-contained HTML file. No backend, no API key, no account, nothing entered leaves the page. Three presets: Busy public map (0/100, Measure first, then tune, 30.5 seconds now, 4.5 after), Department portal (82/100, Tune the small wins, 5.3 seconds now, 4.5 after), Well-tuned site (100/100, nothing left to fix, 2.3 seconds).

## Facts used

- Shared instances pool several services on the same processes and are generally recommended; dedicated instances suit services with constant or compute-intensive requests; too many dedicated services will likely hurt performance (Esri, Tune services to meet user needs).
- Min and max instances per machine; setting min below max frees memory when a service is idle (Esri, Configure service instance settings).
- Scale-dependent rendering, remove unused layers, validate definition queries, simplify symbology, cache maps when the data changes infrequently, index the fields used for querying or rendering, and dynamic maps with 100 or more hosted feature layers slow down (Esri, Tune services using best practices).

Scoring weights, the draw-time estimate, the instance numbers, and the effort estimate are planning rules from practice, labelled as such on the page, not Esri numbers.

## Run it

Open `index.html` in a browser, or visit the live demo at https://janakigattu.github.io/projects/arcgis-enterprise-performance-tuning-planner/

## Talk to Janaki

Ten years of ArcGIS Enterprise administration, across Caltrans, HNTB, Maximus, Cybertech, Geosys, and TCS. Email gjanaki360@gmail.com with the symptom, the score, and the top fix, or book a session at https://janakigattu.github.io/#book
