# ArcGIS Data Reviewer Planner

An error your checks miss is found by a user, a customer, or an auditor, and each one costs more than the last. This planner turns the Data Reviewer setup into a plan before the first check runs: the check types, the migration off .rbj batch jobs, the correction workflow, and the work to close the gaps.

## What it does

Pick the data theme (parcels, addresses, roads, utilities, water, or something else), where the checks live today (no automated checks yet, ArcMap .rbj batch jobs, Reviewer rules in ArcGIS Pro, or a mix), and count the attribute and table checks, the spatial checks, the geometry checks, and the database checks, the feature classes they run on, and the people who work the error list, then answer thirteen checks and get a readiness score out of 100, a verdict (Ready to build, Fix the gaps first, or Not ready yet), the gaps to close with the fix for each, the answers that still need a real answer, the check counts (total checks, checks per feature class, checks per reviewer, the dominant category, and the migration note for the current state), the work to close the gaps in person-days and weeks for one person and a team of two, a three-phase plan sized to that work, and a ten-item printable pre-build checklist in order.

It covers thirteen checks in four groups:

- **Check design (30 points):** each check named with its condition and feature class (8), checks covering the error types the team actually finds (8), severity set per check (7), checks run on a sample of real data before going live (7).
- **Migration path (30 points):** checks living as Reviewer rules in the geodatabase (10), legacy .rbj batch jobs converted or none to convert (10), Data Reviewer licence in place (10).
- **Correction workflow (25 points):** every error with a named owner in the review cycle (9), correction cycle with a named fixer and deadline (8), verified errors re-checked before publishing (8).
- **Operations (15 points):** checks running on a schedule (5), error counts reported per check (5), checks reviewed after every schema change (5).

One rule is built in from the documentation itself. A check that has never run on real data is a guess, not a check, so if the checks have never been run on a sample of real data, the verdict stays at Not ready yet whatever the score says.

Three presets: a county parcels setup with 18 checks on 4 feature classes that scores 97 and is ready to build, a city addresses setup with 18 checks on 6 feature classes that scores 74 and has two gaps to close, and a utility network with 4 checks on 8 feature classes that scores 32 and is not ready yet.

## How to run it

Open `index.html` in any browser. No backend, no API key, nothing is sent or stored.

## Sources

- Terminology used in data validation, ArcGIS Pro documentation (Data Reviewer checks automate the validation of one condition; Reviewer rules are preconfigured checks created in Pro and stored in the geodatabase; the error life cycle has three cycles, review, correction, and verification; Reviewer batch jobs are containers for checks; the Reviewer workspace route is deprecated, migrate to Data Reviewer-based validation attribute rules)
- Batch jobs and Data Reviewer, ArcMap documentation (the check catalogue by category: Default, Database Validation, Duplicate Geometry, Event, Feature on Feature, Polygon, Polyline, Spatial Parameter Evaluation, Table, Z Value, Advanced; batch jobs saved as .rbj files)
- Migration from ArcMap to ArcGIS Pro for data validation, ArcGIS Pro documentation (existing Reviewer sessions and batch jobs created in ArcMap can be reused in Pro; .rbj files added to a project from the Catalog pane)
- Prior steps on this site: GIS Data Quality Scorecard, ArcGIS Enterprise Attribute Rules Planner, Enterprise Geodatabase Design Planner

## Next step

Email Janaki at gjanaki360@gmail.com with the domain, the score, and the first gap, or book a session and bring the dataset that needs the checks.
