# AI Pilot to Production Gate Checker

The pilot went well. That is not the same as ready for production. The gate asks whether the harness was proven, the success number was hit on real work, and someone owns what happens next.

## What it does

Answer the checks for one finished AI pilot and get a readiness score out of 100, a go or no-go verdict (Ship it, Fix the gaps first, or Keep it in pilot), the gaps to close with the fix for each, the answers that still need a real answer, the work to close the gaps in person-days and weeks, a three-phase plan sized to that work, and a ten-item go-live checklist in the order to work in.

It covers the four places a pilot fails the gate:

- **Pilot results (30 points):** the success number hit, measured on real users doing real work, and the failure rate inside the limit agreed before the pilot.
- **Guardrails proven (30 points):** the third failed call fallback tested and working, the cost inside the ceiling for the whole pilot, and every call logged with the logs reviewed.
- **Data and access (20 points):** the data refreshes on a schedule, access is scoped with a named rollout list, and sensitive data is handled.
- **Operations (20 points):** a named production owner, a way for users to report a wrong answer, a tested rollback, and monitoring of usage, cost, and quality.

One rule from Janaki's Harness Engineering article is built in. If the third failed call fallback was never tested, the verdict is Keep it in pilot whatever the score says, because the harness has not been proven on the one failure that reaches a user. The six harness gates are quoted on the page: tools and data list, write access scoped, third failed call fallback, isolated execution, cost ceiling, full logging.

Three presets: a document intake pilot that scores 100 and is ready to ship, an email triage pilot that is blocked because the fallback was never tested, and a report drafting pilot whose data refresh and rollback are not ready.

## How to run it

Open `index.html` in any browser. No backend, no API key, nothing is sent or stored.

## Sources

- Harness Engineering, Janaki Gattu, LinkedIn article (the six gates of the Harness Readiness Check)
- Prior steps on this site: AI Pilot Planner, AI Assistant Shadow Mode Planner, AI Assistant Recall and Rollback Planner, AI Assistant Monitoring Dashboard

## Next step

Email Janaki at gjanaki360@gmail.com with the use case, the score, and the first gap, or book a session and bring the pilot that is waiting for a go decision.
