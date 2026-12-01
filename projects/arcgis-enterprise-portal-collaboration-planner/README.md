# ArcGIS Enterprise Portal Collaboration Planner

Sharing a map between two organisations sounds like sending a link. It is a trust agreement, a firewall rule, and a version check first.

Pick the two sides, the direction, and the content, and get a readiness score out of 100, a verdict to invite or fix first, what travels as a copy and what travels as a reference, the setup steps in order, a four-phase plan, and a checklist that proves the setup before the invite goes out.

## What it does

- Scores the collaboration on five parts: versions (25), direction (15), content fit (20), trust and network (20), readiness checks (20).
- Blocks the verdict when one side is below the minimum version: 10.5 for Enterprise to Enterprise, 10.5.1 for Enterprise to ArcGIS Online.
- Names the host for you: ArcGIS Online hosts whenever it takes part, and an Enterprise organisation can only collaborate with one ArcGIS Online organisation at a time.
- Shows how each content type travels: feature layers as copies or references, maps and scenes as one-way copies, web apps as one-way copies with the rule that ArcGIS Online cannot send them and the recipient must be on the same version or later.
- Names the gaps with the fix and the effort in person-days for each, a four-phase plan sized to the effort, the eight setup steps in host and guest order, and a ten-item printable checklist.
- Three sample collaborations: two counties both on 11.3 (100, ready to invite), a city on 11.1 with ArcGIS Online hosting (89, ready to invite), and a 10.5 portal against a 12.0 portal with two-way edits and no certificate trust (36, not ready yet).
- Print button and a copy-the-verdict button.

## Sources

- Esri, Create a distributed collaboration, Portal for ArcGIS 11.3.
- Esri, Collaborate with earlier releases of ArcGIS Enterprise, 12.0.
- Esri, Share content with collaboration groups, ArcGIS Online.
- Same portfolio: ArcGIS Enterprise Content Promotion Planner, ArcGIS Enterprise User Type Licence Planner, Esri COTS App Showcase.

## Run it

Open `index.html` in a browser. No backend, no API key, nothing you type leaves the page.

## What to do next

Email Janaki with the two versions, the direction, and the score: [gjanaki360@gmail.com](mailto:gjanaki360@gmail.com?subject=Portal%20collaboration%20plan). Or book a session and bring the collaboration shape.
