# ArcGIS Velocity Planner

The sensor does not wait for the monthly report. Design the feed, the analytic, and the alert before the first event arrives, or the first incident will design them for you.

Pick the analytic type, name the feed, count the rate, and get a design score out of 100, the numbers that size the feed, the four-step pipeline for the goal, the gaps to close, a phased plan, and a printable checklist. Three samples are built in: city fleet tracking that is ready to build, air quality sensors that are half built, and river gauges starting from scratch.

## What it does

- Two analytic types, real-time and big data, plus both in order; eight real feed types from Esri documentation (Kafka, MQTT, Stream Layer, HTTP Receiver, HTTP Poller, Feature Layer feed, GTFS, RSS), each labelled polling or streaming.
- Six goals, each with its own four-step pipeline using the real Esri tool names: Filter, Calculate Field, Detect Incidents, Calculate Distance, Join Features, Calculate Motion Statistics, Summarize Data, Analyze Patterns.
- The numbers that size the feed: events per day, features stored, and storage at 500 bytes per event. Keep latest stores one feature per tracked asset; a stream layer or a message output stores nothing.
- Two verdict caps keep the score honest: no feed named caps the verdict at Redesign the analytic, and no output named caps a Ready verdict at Fix the design first.
- The plan is sized to the gaps: person-days, weeks for one person and for a team of two, four phases, and a ten-item printable checklist.

## How to run it

Open `index.html` in any browser. No backend, no API key, no account. Nothing typed leaves the page. Print prints the results.

## Sources

Esri, Real-time analysis, ArcGIS Velocity documentation; Esri, Work with feeds, ArcGIS Velocity documentation; Esri, Real-time data streaming and analytics system (SaaS), ArcGIS Architecture Center; Esri, Test Results for Evaluating Performance with ArcGIS Velocity, ArcGIS Architecture Center. The scoring weights, the 500-byte storage rule, and the day rates are planning rules from practice, not Esri numbers. The ArcGIS GeoEvent Server planner covers the on-premises real-time server, and the ArcGIS Monitor deployment planner covers watching the deployment once it is live.

## What to do next

Email Janaki Gattu at gjanaki360@gmail.com with the feed type, the events per second, and the score, or book a session at https://janakigattu.github.io/#book. She designs real-time analytics in ArcGIS Velocity and GeoEvent Server, and she runs the ArcGIS Enterprise behind them.
