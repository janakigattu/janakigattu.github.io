# ArcGIS Enterprise Disconnected Environment Planner

ArcGIS Online does not exist behind an air gap. Every service your users take for granted, basemaps, geocoding, routing, elevation, print, has to point at a local replacement or it fails the first time someone opens a map.

## What it does

Say what your deployment must do with no internet access, and get a disconnected readiness score out of 100, the verdict, the local services table showing what works offline and what still points at ArcGIS Online, the gaps to close, and a phased deployment plan with a person-day estimate and a printable checklist.

## How it works

- **The deployment and the network:** pattern (single machine, base, highly available), availability needed (business hours, extended hours, 24/7), Enterprise version (11.0 to 12.0), network (fully disconnected, restricted allowlist proxy, or disconnected production with connected staging), starting point (greenfield, or moving a connected deployment offline).
- **What it must do offline:** five services, each one covered locally, not needed, or still pointing at ArcGIS Online: basemaps, geocoding, routing, elevation, print.
- **What is already in place:** ten checks in three groups: licensing (4), content (3), operations (3).
- **Score out of 100:** offline services 30 (basemaps 10, geocoding 5, routing 5, elevation 5, print 5), pattern fit 20, network and version 20 (staging 10, restricted 7, disconnected 4; version 12.0 is 10 down to 11.0 is 2), readiness checks 30 (3 points each).
- **Verdicts:** Ready to run disconnected at 75 and above, Run one pattern first at 50 to 74, Close the gaps first at 25 to 49, Not ready yet below 25.
- **Two caps keep the score honest:** with any service still pointing at ArcGIS Online the verdict caps at Run one pattern first, because ArcGIS Online does not exist in a disconnected environment. With no licence files for the chosen version the verdict caps at Close the gaps first, because there is nothing to authorise offline. The caps apply least strict first, so when both bite the stricter one wins and both notes are shown.
- **Effort:** 4 days for the offline build, plus the gap days, plus 3 days for moving a connected deployment offline, plus 2 days for a highly available pattern, split across four phases.

Three presets: Defence agency, ready (100, Ready to run disconnected, 0 gaps, 6.0 person-days); County, halfway (68, Run one pattern first, 7 gaps, 16.0 person-days); Small team, starting from scratch (7, Not ready yet, 16 gaps, 29.0 person-days). Clear all gives 26, Close the gaps first, 15 gaps, 24.0 person-days.

## Facts it stands on

- The portal licence file is a .json file from My Esri, and ArcGIS Pro licences can be checked out for offline use in a disconnected environment.
- Server authorisation works offline: generate the authorize.txt file on the server, upload it at the My Esri secure-site activation page, download the authorisation (.ecp) file, and open it in the Software Authorization Wizard.
- In a disconnected deployment every service must point to local resources. The default locator uses ArcGIS Online and is not available in disconnected deployments, so the team provides its own locator services.
- For organisations with limited or no internet access, basemaps are built as tile packages in ArcGIS Pro (map or vector tile packages) and used locally from the Enterprise portal as hosted tile layers.
- Score weights, verdict bands, and effort estimates are planning rules from practice, not Esri numbers, and the page says so.

## How to run it

Open `index.html` in a browser. No backend, no API key, no account. Nothing typed is sent or stored.

## Call to action

Email Janaki with your network, your services, and your score: [gjanaki360@gmail.com](mailto:gjanaki360@gmail.com?subject=ArcGIS%20Enterprise%20disconnected%20deployment%20for%20my%20team). Or book a session on the portfolio home page.
