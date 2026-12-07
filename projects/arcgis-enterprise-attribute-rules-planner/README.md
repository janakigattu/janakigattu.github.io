# ArcGIS Enterprise Attribute Rules Planner

Bad data caught at the keyboard costs a minute. The same error found in a report costs a week. This planner turns the attribute rule design into a plan before the first rule is added: the rule types, the Arcade expressions, the versioning, and the work to close the gaps.

## What it does

Pick the domain (utility network assets, parcels, addresses, facilities and assets, field data, or something else), the versioning (branch, traditional, or not versioned), and count the immediate calculation rules, batch calculation rules, constraint rules, and validation rules, the fields they touch, and the editors who will edit the data, then answer thirteen checks and get a readiness score out of 100, a verdict (Ready to build, Fix the gaps first, or Not ready yet), the gaps to close with the fix for each, the answers that still need a real answer, the rule counts (total rules, immediate against deferred, rules per field, rules per editor, and the versioning note for deferred rules), the work to close the gaps in person-days and weeks for one person and a team of two, a three-phase plan sized to that work, and a ten-item printable pre-build checklist in order.

It covers thirteen checks in four groups:

- **Rule design (30 points):** right rule type per rule (8), Arcade expressions tested on real rows (8), rules assigned to the right subtypes (7), evaluation order reviewed where one calculation feeds another (7).
- **Data model fit (30 points):** GlobalID field present (10), editor tracking enabled (10), branch versioning set or every rule immediate only (10).
- **Testing and rollout (25 points):** rules tested on a copy of the data (9), batch and validation rules evaluated and errors cleared before publishing (8), feature service published with the Validation capability (8).
- **Operations (15 points):** constraint error messages in plain language (5), every rule documented with owner and error number (5), rules reviewed after every schema change (5).

One rule is built in from the documentation itself. An untested Arcade expression is the fastest way to block every edit or write the wrong value into every feature, so if any expression has not been tested on real rows, the verdict stays at Not ready yet whatever the score says.

Three presets: a small water district with 8 rules on 5 fields that scores 97 and is ready to build, a mid-size electric utility with 17 rules on 9 fields that scores 81 and has two gaps to close, and a large parcel fabric with 36 rules on 14 fields that scores 41 and is not ready yet.

## How to run it

Open `index.html` in any browser. No backend, no API key, nothing is sent or stored.

## Sources

- Evaluate attribute rules, ArcGIS Pro documentation (immediate rules run during the edit, calculation first then constraint; batch and validation rules run at a user-specified time, batch first then validation; the Validation Status field)
- Calculation attribute rules, ArcGIS Pro documentation (immediate and batch calculation rules; batch and validation rules only on branch versioned datasets, evaluated through a feature service with the Validation capability)
- Add Attribute Rule, ArcGIS Pro documentation (branch versioning, GlobalID, editor tracking, exclusive lock, minimum client ArcGIS Pro 2.1)
- Attribute Rules: What is new in ArcGIS Pro 2.3 and ArcGIS Enterprise 10.7, Esri blog (immediate rules in Pro 2.2, batch and validation rules in Pro 2.3 and Enterprise 10.7, Arcade FeatureSet)
- Attribute Rule properties, ArcGIS Pro documentation (calculation rule evaluation order is the order the rules were added)
- Prior steps on this site: GIS Data Quality Scorecard, Enterprise Geodatabase Design Planner, ArcGIS Enterprise Branch Versioning Planner

## Next step

Email Janaki at gjanaki360@gmail.com with the domain, the score, and the first gap, or book a session and bring the dataset that needs the rules.
