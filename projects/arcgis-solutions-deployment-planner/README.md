# ArcGIS Solutions Deployment Planner

The solution is free, and it deploys in an afternoon. The data it lands on is neither. This planner checks whether the ArcGIS Solution you picked fits the target you picked, whether the data is ready, and what the deployment actually creates, then builds the plan to deploy it.

## What it does

A working single-file web app. Pick one of six ArcGIS Solutions, pick the target (ArcGIS Online or ArcGIS Enterprise), say what state the data is in, name the people, and answer ten readiness checks, and get:

- A deployment readiness score out of 100, with a verdict: Ready to deploy (75 and above), Deploy with gaps (50 to 74), Fix the foundations first (25 to 49), or Start with the data, not the deploy (below 25)
- A compatibility check that says plainly when a solution cannot deploy to the target you picked: Electric Distribution Data Management is ArcGIS Online only, the Gas and Pipeline Referencing Utility Network Foundation and the Pipeline Referencing Foundation are Enterprise only, and a disconnected Enterprise deployment cannot deploy a solution before Enterprise 12.2
- The information products the deployment creates, from Esri's documentation for that solution
- Who needs what: the Creator user type to deploy, Pro for the editors, Viewer for the viewers, Mobile Worker for the field workers
- The gaps to close, heaviest first, with the fix and the effort for each one
- A four-phase deployment plan sized to the effort, with calendar time for one person and for a team of two
- A printable checklist of every deployment step, in order

Three presets fill the form with typical deployments: a water utility ready to deploy on Enterprise, an electric deployment aimed at the wrong target, and a Pipeline Referencing deployment starting from scratch. Change any answer and the plan follows. A print button produces a clean copy of the plan.

## How it works

Single self-contained `index.html`. No backend, no API key, no account. The calculation runs entirely in your browser, and nothing you enter leaves the page.

## Sources

Solution requirements and information products are Esri's published numbers and lists, checked 5 December 2026:

- Solutions are included with an ArcGIS Online subscription and ArcGIS Enterprise licensing, at no additional cost; deploy from the ArcGIS Solutions app with a Creator user type or higher: ArcGIS Solutions FAQs (doc.arcgis.com/en/arcgis-solutions/latest/get-started/faqs.htm), Requirements for deploying a solution (doc.arcgis.com/en/arcgis-solutions/latest/app/requirements-for-deploying-a-solution.htm), Deploy a solution (doc.arcgis.com/en/arcgis-solutions/latest/app/deploy-an-arcgis-solution.htm)
- Address Data Management: ArcGIS Online, ArcGIS Pro 3.5 or later, Field Maps, Survey123 Connect (doc.arcgis.com/en/arcgis-solutions/latest/reference/introduction-to-address-data-management.htm)
- Water Distribution Utility Network Foundation: ArcGIS Enterprise, ArcGIS Pro 2.9 or 3.1 (Standard or Advanced), Creator with the Utility Network user type extension (doc.arcgis.com/en/arcgis-solutions/11.1/reference/introduction-to-water-distribution-utility-network-foundation.htm)
- Sewer Data Management: ArcGIS Enterprise, ArcGIS Pro 3.4 or later, Field Maps (doc.arcgis.com/en/arcgis-solutions/12.0/reference/introduction-to-sewer-data-management.htm)
- Pipeline Referencing Foundation: ArcGIS Enterprise 11.3 or 11.5, Pipeline Referencing extension, ArcGIS Pro 3.3 or 3.5 (doc.arcgis.com/en/arcgis-solutions/12.0/reference/introduction-pipeline-referencing-foundation.htm)
- Gas and Pipeline Referencing Utility Network Foundation: ArcGIS Enterprise, ArcGIS Pro 3.3 (doc.arcgis.com/en/arcgis-solutions/11.3/reference/introduction-to-gas-and-pipeline-referencing-utility-network-foundation.htm)
- Electric Distribution Data Management is ArcGIS Online only: Esri Community (community.esri.com/en/discussion/1357320/electric-distribution-data-management-solution-for-arcgis-enterprise)
- The 2021 renames, Data Management for ArcGIS Enterprise to Utility Network Foundation: Esri blog (esri.com/arcgis-blog/products/arcgis-solutions/water/utility-data-management-arcgis-solutions-update)

## Limits

The readiness score bands, the per-dataset day rates, and the phase splits are planning rules from practice, not Esri numbers. Your real effort depends on the state of the source data and how much of it already exists in a clean state. Esri can change solution requirements with a release, so check the current documentation for the solution before you deploy. If a number here disagrees with Esri's documentation, the documentation wins.

## How to run it

Open `index.html` in any modern browser, or visit the live demo at https://janakigattu.github.io/projects/arcgis-solutions-deployment-planner/

## What to do next

Deploying an ArcGIS Solution, or untangling one that was deployed to the wrong target? Email Janaki at gjanaki360@gmail.com with the solution, the target, and the deployment score, and she will tell you whether the plan holds up, what to change, and what to do first. Or book a session at https://janakigattu.github.io/#book and bring the plan this page built.
