# ArcGIS Enterprise Workflow Manager Planner

Every GIS team has a job that lives in somebody's inbox, and when that person goes on leave, the job goes with them.

## What it does

Say how jobs are tracked today and what the team runs, and get:

- A job readiness score out of 100, with a verdict: Ready to run jobs in Workflow Manager (75+), Build the templates first (50-74), Fix the tracking first (25-49), or Jobs are falling through the cracks (below 25)
- A job-template starter set for each job type you tick, with the steps in order: data maintenance and corrections, map production, QA review, field collection follow-up, service publishing, data requests
- The gaps to close, each with the fix and the effort in person-days
- The workload the templates have to carry: steps a month, and the person-days to clear the jobs already waiting
- A four-phase rollout plan (Write down how jobs run today, Build the job templates, Run the first jobs in Workflow Manager, Watch, report, and improve) sized to the effort, with weeks for one person and a team of two
- A ten-item printable checklist, plus the eight rollout steps in order from Esri documentation

Two verdict caps keep the score honest: jobs that live in a spreadsheet or nowhere, with no named owner for any step, cannot reach Build the templates first, and jobs that change production data with nobody reviewing the work before it is posted cannot reach Ready to run jobs in Workflow Manager. Three presets: County, jobs run in Workflow Manager (100, Ready to run jobs in Workflow Manager, 2 waiting jobs, 1.0 person-days to clear); City, spreadsheets and a group queue (44, Fix the tracking first, 6 gaps, 11.5 person-days); Department, inbox and no owner (11, Jobs are falling through the cracks, 9 gaps, 17.0 person-days).

## How to run it

Open `index.html` in any browser. No backend, no API key, no account. Nothing you type is sent anywhere or stored anywhere.

## Sources

- Esri, "Introducing ArcGIS Workflow Manager in ArcGIS Online" (https://www.esri.com/arcgis-blog/products/workflow-manager/announcements/introducing-arcgis-workflow-manager)
- Esri Developer, "Resources and operations, ArcGIS Workflow Manager" (https://developers.arcgis.com/workflow-manager/rest/resources-and-operations/)
- Esri, "Orchestrating Utility Network Editing Workflows with ArcGIS Workflow Manager and ArcGIS Web Editor" (https://www.esri.com/arcgis-blog/products/web-editor/data-management/orchestrating-utility-network-editing-workflows-with-arcgis-workflow-manager-and-arcgis-web-editor)
- Esri, "Schedule and manage recurring jobs" (https://enterprise.arcgis.com/en/workflow/11.3/administer/schedule-and-manage-recurring-jobs.htm)
- Esri, "Create jobs using an ArcGIS Survey123 webhook" (https://enterprise.arcgis.com/en/workflow/12.0/administer/create-jobs-using-a-webhook.htm)
- Prior and next steps on this site: the Field Data Collection Planner brings the field work in, the ArcGIS Enterprise Branch Versioning Planner settles how versions are made, the Utility Network Migration Planner and the Enterprise Geodatabase Design Planner hold the data the jobs change, and the Enterprise GIS Governance Scorecard scores the governance around all of it
- Scoring weights, verdict bands, and effort estimates are planning rules from practice, not Esri numbers.

## Next step

Email Janaki with the job type your team runs most and the score: [gjanaki360@gmail.com](mailto:gjanaki360@gmail.com?subject=Workflow%20Manager%20plan%20for%20my%20GIS%20team). Or book a session: [janakigattu.github.io](https://janakigattu.github.io/).
