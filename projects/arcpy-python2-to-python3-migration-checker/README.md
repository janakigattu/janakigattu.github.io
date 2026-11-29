# ArcPy Python 2 to 3 Migration Checker

ArcMap retired on March 1, 2026, and the scripts did not retire with it. Paste a Python 2 script and this checker finds every line that will not run in ArcGIS Pro, in order, with the exact fix.

## What it does

- Paste any Python 2 / arcpy.mapping script, or pick one of four presets: a map export script, a nightly data QA script, a batch geoprocessing script, and a Pro-ready sample that scores 100.
- 42 rules in three groups: arcpy.mapping to arcpy.mp renames (26 rules), Python 2 to 3 syntax (16 rules), and the toolboxes that did not move to Pro.
- Output: a readiness score out of 100, a verdict (Ready to run in ArcGIS Pro, Fix the blockers first, Needs a rewrite pass, Rebuild around arcpy.mp), counts by severity, a fix effort estimate in minutes, and a findings table with the line number, the code, the finding, and the fix.
- Copy checklist button copies a plain-text summary of the score and every finding. Print button prints the result.

## How the score works

A Blocker costs 12 points, a Must fix costs 6, a Warning costs 3, floored at 0. Fix effort is 20 minutes per Blocker, 10 per Must fix, 5 per Warning. Both are planning rules from practice, not Esri numbers, and are labelled as such on the page.

## What it does not do

It matches text patterns. It does not run your code, and a clean score does not prove the script runs. Some fixes need judgment: ListDataFrames becomes listMaps() only once you have the project object in hand. Run Analyze Tools For Pro in ArcGIS Pro for the full check, and test the script against a copy of the data.

## Sources

- Esri, Migrating from arcpy.mapping to ArcGIS Pro: https://pro.arcgis.com/en/pro-app/3.3/arcpy/mapping/migratingfrom10xarcpymapping.htm
- Esri, Python migration from 10.x to ArcGIS Pro: https://pro.arcgis.com/en/pro-app/3.4/arcpy/get-started/python-migration-for-arcgis-pro.htm
- The ArcMap move itself is priced in the ArcMap to ArcGIS Pro Migration Planner on this portfolio.

## How to run it

Open index.html in any browser. No server, no API key, no account. Nothing pasted leaves the page.

## Call to action

Email Janaki with the score and the blocker count at gjanaki360@gmail.com, or book a session and bring the script that worries you most.
