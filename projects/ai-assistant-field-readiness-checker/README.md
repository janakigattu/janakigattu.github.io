# AI Assistant Field Readiness Checker

Your field crew works where the signal does not. An assistant built for the office will fail them at the worst moment: at the asset, with gloves on, no bars on the phone.

## What it does

Say how the field crew works (task, crew size, field hours, connectivity) and what the assistant can do offline (offline answers, packaged data, input mode, safety rule, sync, conflict rule, fallback, training, review) and get:

- A field-readiness score out of 100, with a verdict: Field-ready (75+), Fix the offline gaps first (50-74), or Do not send it to the field (below 50)
- The gaps to close, each with the fix and the effort in person-days
- An offline plan: what to package before the crew leaves, including the task's own records and an offline drill
- A sync plan: automatic or manual sync when back in coverage, and the conflict rule for when the office and the field disagree
- A four-phase plan (Package the field kit, Prove it offline, Train the crew, Go live and review) sized to the effort, with weeks for one person and a team of two
- A ten-item printable checklist

Two verdict caps keep the score honest: a crew working offline with an assistant that needs a connection for every answer cannot reach Field-ready, and safety-critical answers with nobody reviewing them cannot either. Three presets: County roads crew, offline valleys (100, Field-ready); City inspections, patchy signal (54, Fix the offline gaps first); Utility crew, no signal, online-only assistant (10, Do not send it to the field).

## How to run it

Open `index.html` in any browser. No backend, no API key, no account. Nothing you type is sent anywhere or stored anywhere.

## Sources

- ArcGIS Field Maps offline map areas and sync (Esri documentation, Download maps): maps prepared for offline use keep working without a data connection and receive updates when the crew is back in coverage
- Survey123 works offline by default, with sync when connectivity returns (Esri community guidance)
- The harness thinking, including the human in charge and the fallback on the third failed call, from Janaki Gattu's LinkedIn article "Harness Engineering: The Discipline That Separates Working Agents from Expensive Demos" (24 Nov 2026)
- Prior and next steps on this site: the Field Data Collection Planner sizes the field job, the AI Assistant Escalation Planner plans the handoff when the assistant cannot answer, and the AI Assistant Human-in-the-Loop Checker sets the review rule
- Scoring weights, verdict bands, and effort estimates are planning rules from practice, not vendor numbers

## Next step

Email Janaki with your field task, the connectivity where the crew works, and your score: [gjanaki360@gmail.com](mailto:gjanaki360@gmail.com?subject=AI%20assistant%20field%20readiness%20for%20my%20crew). Or book a session: [janakigattu.github.io](https://janakigattu.github.io/).
