# ArcGIS Data Interoperability ETL Planner

**The format is never the hard part. The hard part is knowing what every field means before the first load.** This planner scores an ETL job before it is built, names the ETL design, and writes the plan to build it.

## What it does

Pick the one job the ETL run does, count the source and target formats, say whether the target schema, the transformations, and the validation rules are written, choose how the job runs and whether the Pro and Server extensions are licensed, and tick ten readiness checks. The planner returns:

- A readiness score out of 100 (the job 5, sources and targets 25, transform and validate 20, run it and keep it running 20, readiness checks 30) and a verdict: Ready to build the ETL, Close the gaps first, Map it on paper first, or Start with the data, not the tool.
- Two verdict caps that keep the score honest: no target schema written caps the verdict at Map it on paper first, and no Data Interoperability licence in Pro caps a Ready verdict at Close the gaps first.
- The ETL design: source and target format counts, schema state, the tool (Quick Import and Quick Export for a straight copy, a spatial ETL tool built in FME Workbench otherwise), the run mode, and the licence and schedule state.
- The gaps to close, heaviest first, each with the fix and the effort in person-days, a four-phase plan with weeks for one person and a team of two, and a ten-item printable checklist.

Three presets: CAD drawings to GIS, ready (100, Ready to build the ETL); Nightly address updates, half built (63, Close the gaps first); BIM models to GIS, from scratch (5, Start with the data, not the tool). Clear all resets to an empty state.

## How to run it

Open `index.html` in any browser. No backend, no API key, no account. Nothing typed leaves the page. Print prints the plan.

## Facts it is built on

- The ArcGIS Data Interoperability extension is an extract, transform, load (ETL) toolset for spatial and nonspatial data that runs within the ArcGIS geoprocessing framework using Spatial ETL tools authored with Safe Software's FME Workbench, and lets ArcGIS Pro import, use, and export hundreds of file, database, and web data formats. It is installed separately from ArcGIS Pro. (Esri, ArcGIS Pro extensions)
- Installing the extension gives immediate access to WFS and GML-SF datasets; authorizing it with a valid licence adds support for over 100 GIS, CAD, raster, and database formats and access to FME Workbench. Spatial ETL tools are user-created geoprocessing tools, created with FME Workbench in a translation workspace and saved in a toolbox. (Esri, What is the Data Interoperability extension?)
- The Data Interoperability extension for ArcGIS Server lets teams publish map services that contain interoperability data formats and publish authored Data Interoperability tools as geoprocessing services. (Esri, What is the Data Interoperability extension?)

The scoring weights, the gap efforts, and the day rates are planning rules from practice, not Esri numbers, and the page says so.

## What to do next

Email Janaki Gattu at gjanaki360@gmail.com with the job, the format count, and the score, or book a session at https://janakigattu.github.io/ to plan the ETL job together.
