# ArcGIS Enterprise Staging Environment Planner

The patch that breaks production is the one nobody tested anywhere first. A staging environment is where the break happens safely.

Say what production looks like (pattern, version, components, data sizes) and how faithful staging must be (full mirror, scaled down, or minimal), how staging gets its data, and how often it is refreshed, and get a staging readiness score out of 100, the staging machine spec (machines, cores, RAM, disk per component, with totals), the sync steps for the chosen method, the gaps to close with the fix and the effort for each, a four-phase rollout plan sized to the effort, and a printable checklist.

Two verdict caps keep the score honest: with no tested backup of production, the verdict caps at Build a scaled-down staging first, and with a manual rebuild and no refresh planned, it caps at Fix the production gaps first. Minimal staging carries no data stores, and the page says so plainly: it tests app config and upgrades, not data.

Three presets: a small team, ready (100, Ready to build staging, no gaps, 1 machine, 8 cores, 24 GB RAM, 60 GB disk); a department, half-built (61, Build a scaled-down staging first, 4 gaps, 5.0 person-days, 5 machines, 20 cores, 40 GB RAM, 190 GB disk); an enterprise, no staging yet (18, Fix the production gaps first, 8 gaps, 9.5 person-days, 2 machines, 8 cores, 16 GB RAM, 60 GB disk).

The spec minimums come from Esri's published 11.5 system requirements for Portal, ArcGIS Server, and ArcGIS Data Store. The scaling, score weights, verdict bands, and effort estimates are planning rules from practice, not Esri numbers. WebGISDR export and import needs the same version and matching URLs on both sides, and Portal's operational best practices say to test patches in staging before production.

Runs entirely in your browser. No backend, no API key, no account. Nothing you type is sent anywhere, stored anywhere, or seen by anyone.

Live demo: https://janakigattu.github.io/projects/arcgis-enterprise-staging-environment-planner/

Built from Esri's published guidance, with the Sizing Estimator, the High Availability Planner, the WebGISDR Backup and Recovery Planner, the Upgrade Planner, and the Patch Management Planner as the prior and next steps on this site.

Email Janaki with the pattern, the version, and the score: gjanaki360@gmail.com. Or book a session: https://janakigattu.github.io/#book
