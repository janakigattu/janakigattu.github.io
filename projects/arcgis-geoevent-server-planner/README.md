# ArcGIS GeoEvent Server Planner

The map updates once a day. The trucks, the sensors, and the weather do not wait for the nightly refresh.

## What it does

Describe up to three real-time feeds and get the GeoEvent Service design for each feed, the machine shape, the storage to plan for, and the build effort in person-days. One feed is one GeoEvent Service: one input connector, its filters and processors, and its outputs.

## How the plan works

GeoEvent Server is a licensing role of ArcGIS Server. A GeoEvent Service is an input connector, filters and processors, and output connectors, designed in GeoEvent Manager. Input connectors by feed type: vehicle tracking arrives on a REST endpoint, sensors over MQTT, weather alerts as Common Alerting Protocol messages, CAD over a TCP socket, SCADA polled as JSON, social media as RSS. Processing levels: display only (Field Mapper, 2 days), filter and alert (Filter, 4 days), enrich and track (Field Enricher and Track Gap Detector, 6 days), full analytics (Incident Detector, GeoFence, and Field Calculator, 9 days). Machine shape by volume: up to 50 events a second co-located with the hosting Server, 51 to 500 on a dedicated GeoEvent Server machine, above 500 split the highest-volume feed onto its own machine. Storage is priced at 500 bytes per retained event. Readiness score out of 100: feeds defined 30, processing and output chosen 30, deployment answers 15, five ready checks 25. Verdict: 75 or higher Ready to build, 50 to 74 Build after the prep, below 50 Decide the scope first. All of those are planning rules from practice, not Esri numbers, and the page says so.

## Run it

Open `index.html` in a browser. No backend, no API key, no account, nothing sent or stored. Three presets show the range: city fleet tracking (16 events a second, 80 Ready to build, 14 person-days), air quality sensor network (173 events a second, 95 Ready to build, 28 person-days), and emergency weather alerts (8 events a second, 60 Build after the prep, 20 person-days). Print button included.

## Sources

"A quick tour of GeoEvent Server" (Esri, ArcGIS Enterprise documentation) and "Available input connectors" (Esri, ArcGIS Enterprise documentation). Next steps on this site: the ArcGIS Monitor Deployment Planner watches the service once it is live, the ArcGIS Enterprise Incident Response Playbook covers what to do when a feed stops, and the Esri COTS App Showcase shows the dashboard pattern the outputs feed into.

## Talk to Janaki

Email gjanaki360@gmail.com with the feed names, the events per second, and the readiness score, or book a session at janakigattu.github.io and design the GeoEvent Services together.
