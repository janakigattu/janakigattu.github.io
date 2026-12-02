# ArcGIS Linear Referencing System Planner

A road is only a line until it has measures. Without calibration, every crash, sign, and culvert on it is a guess.

## What it does

Say how many routes, calibration points, and event tables you have, and get the LRS readiness score out of 100, the verdict, the calibration coverage, the seven-step build order, the event behavior rules, the gaps to close, and a phased build plan with a person-day estimate and a printable checklist.

## How it works

- **The network:** type (roads, rail, pipeline, transit), route miles, routes, LRS networks.
- **Calibration:** calibration points, measure unit (miles or kilometres), the named linear referencing method (route ID plus measure plus network ID).
- **Events:** point event tables, line event tables, total event rows, editors.
- **Publishing and people:** Enterprise version, whether the geodatabase is branch versioned, and seven readiness checks (centerline cleaned, route IDs stable, calibration source documented, event tables inventoried, behavior decided, editors trained, conflict prevention decided).
- **Score out of 100:** data 30, calibration 25, events 20, publishing 15, workflow 10.
- **Verdicts:** Ready to build the LRS at 75 and above, Build after the prep at 50 to 74, Decide the scope first below 50.
- **Two caps keep the score honest:** with no calibration points the verdict caps at Decide the scope first, because an LRS without measures is not an LRS. Without a branch versioned geodatabase it caps at Build after the prep, because LRS data published as a service must be branch versioned.
- **Effort:** 2 days to build the dataset, 200 route miles of centerline cleanup a day, 100 calibration points loaded a day, 1 day per network, 1.5 days per event table, 2 days to publish and test, half a day per editor for training capped at 5, plus 20 percent rework when the centerline is not cleaned.

Three presets: County roads, ready (100, Ready to build the LRS, 35.2 person-days); State highway, halfway (53, Build after the prep, 100.5 person-days); Rail, starting from scratch (0, Decide the scope first, 14.7 person-days).

## Facts it stands on

- The LRS data model from Esri: a single centerline polyline feature class stores the geometry for multiple routes; calibration points store measure values, route references, and network IDs; the combination is the linear referencing method. Feature classes and tables are created with all necessary fields by the Create LRS tool.
- LRS data published as a service must be branch versioned, with the Version Management capability enabled.
- Event behaviors from Esri: Stay Put preserves the geographic location, Move preserves the measures, Retire preserves both and retires the event. The default for calibrate, retire, extend, reassign, realign, and reverse is Stay Put; cartographic realignment defaults to Honor Route Measure. Events are not updated until Apply Event Behaviors runs after the route edit.
- Generate Routes re-creates route shapes and applies calibration changes, and a derived network updates with the line network.
- Score weights, verdict bands, density guidance, and effort estimates are planning rules from practice, not Esri numbers, and the page says so.

## How to run it

Open `index.html` in a browser. No backend, no API key, no account. Nothing typed is sent or stored.

## Call to action

Email Janaki with the network type, the route miles, and the score: [gjanaki360@gmail.com](mailto:gjanaki360@gmail.com?subject=ArcGIS%20linear%20referencing%20system%20for%20my%20team). Or book a session on the portfolio home page.
