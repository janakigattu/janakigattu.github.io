# ArcGIS Indoors Planner

**The building is on the map. The visitor is lost in the lobby anyway, because the floor plan never became a map.** This planner scores an indoor map before it is built, names the indoor design, and writes the plan to build it.

## What it does

Pick the one job the indoor map does, count the buildings, levels, and rooms, name the floor plan source and its georeferencing, choose the Indoors apps and the positioning, say whether the indoor network, the publish, and the licence are in place, and tick ten readiness checks. The planner returns:

- A readiness score out of 100 (the job 5, buildings and floor plans 25, indoor design 20, publish and operate 20, readiness checks 30) and a verdict: Ready to build the indoor map, Close the gaps first, Model it on paper first, or Start with the floor plan, not the tool.
- Two verdict caps that keep the score honest: no floor plan source named caps the verdict at Model it on paper first, and indoor positioning in scope with no survey planned caps a Ready verdict at Close the gaps first.
- The indoor design: building, level, and room counts with the floor plan source, the apps, the positioning and its survey state, the network, the publish state, and the licence.
- The gaps to close, heaviest first, each with the fix and the effort in person-days, a four-phase plan with weeks for one person and a team of two, and a ten-item printable checklist.

Three presets: Corporate office wayfinding, ready (100, Ready to build the indoor map); Hospital campus, half built (71, Close the gaps first); University from paper plans, from scratch (10, Start with the floor plan, not the tool). Clear all resets to an empty state.

## How to run it

Open `index.html` in any browser. No backend, no API key, no account. Nothing typed leaves the page. Print prints the plan.

## Facts it is built on

- The ArcGIS Indoors Information Model supports the management of indoor GIS information necessary to share properly configured web maps and mobile map packages for use with Indoor Viewer, Indoor Space Planner, ArcGIS Indoors for iOS, and ArcGIS Indoors for Android. It is available for an organisation licensed with the Indoors extension. (Esri, ArcGIS Indoors Information Model)
- Sites, Facilities, and Levels are required to support IPS dataset functionality; Units, Details, Pathways, and Transitions are recommended. The model is applied with the Create Indoors Database tool, and data is loaded from BIM files with the Import BIM To Indoor Dataset tool or from CAD sources with the Import Floorplans To Indoors Geodatabase tool. The Network feature dataset should not be versioned. (Esri, ArcGIS Indoors Information Model; Esri, Set up an IPS Data Model)
- An indoor positioning system gives the familiar blue dot on an indoor map. ArcGIS IPS uses Bluetooth beacons and works on both iOS and Android, with Wi-Fi based positioning on Android. Apple IPS needs the floor plans in Indoor Mapping Data Format (IMDF) and membership in the Apple Indoor Maps Program. (Esri, Configure the indoor positioning system; Esri, Apple Indoor Positioning for ArcGIS Indoors)
- To configure ArcGIS IPS, surveys are recorded inside the facilities with the ArcGIS IPS Setup app, the recordings are uploaded, and the Generate Indoor Positioning File tool builds the positioning file that goes into the mobile map package. The positioning file is validated before it ships. (Esri, Configure the indoor positioning system)

The scoring weights, the gap efforts, and the day rates are planning rules from practice, not Esri numbers, and the page says so.

## What to do next

Email Janaki Gattu at gjanaki360@gmail.com with the use case, the building count, and the score, or book a session at https://janakigattu.github.io/ to plan the indoor map together.
