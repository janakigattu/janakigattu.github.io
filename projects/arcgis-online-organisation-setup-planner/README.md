# ArcGIS Online Organisation Setup Planner

Set up ArcGIS Online in a hurry and you spend the first year cleaning it up. This planner sizes the users, the content, the groups, and the security first, then builds the phased setup plan.

## What it does

A working single-file web app. Enter your named users by user type, the content to bring in, the groups and sharing model, the security choices, and the answers to five readiness questions, and get:

- A setup readiness score out of 100, with a verdict: Ready to set up (80 and above), Set up with gaps (50 to 79), or Fix the foundations first (below 50)
- The recommended user-type mix with the annual credit allowance math: Creator 500 credits, Contributor 250, Mobile Worker 250, Viewer 0, Editor 250
- The sharing model recommendation: groups by team, private by default, or open organisation, with the trade-off stated plainly
- A phased setup plan in five phases (activate and configure, members and groups, content and apps, security and sharing, training and go live), sized to the numbers entered
- A person-day estimate with calendar time for one person and for a team of two
- The top five gaps with the fix for each one
- A printable checklist of every setup step, in order

Three presets fill the form with typical organisations: a small team, a department, and an enterprise. Change any number and the plan follows. A print button produces a clean copy of the plan.

## How it works

Single self-contained `index.html`. No backend, no API key, no account. The calculation runs entirely in your browser, and nothing you enter leaves the page.

## Sources

Credit allowances per user type are Esri's published numbers, checked 4 December 2026:

- Creator 500, Contributor 250, Mobile Worker 250, Viewer 0: ArcGIS Online pricing page (arcgis.com/features/plans/pricing.html) and ArcGIS Online credits overview (esri.com/en-us/arcgis/products/credits/overview)
- Editor 250 credits in subscriptions that still offer it
- Setup steps: Esri's ArcGIS Online Implementation Guide (activate the subscription, configure organisation settings, create groups, add members, create content) and Get started with administration (doc.arcgis.com/en/arcgis-online/administer)
- Enterprise logins: Set up SAML logins (doc.esri.com/en/arcgis-online/latest/administer/saml-logins.html), SAML 2.0 organisation-specific logins
- MFA: Configure security settings (doc.esri.com/en/arcgis-online/latest/administer/configure-security.html) and Esri's guide to configuring MFA for ArcGIS logins

## Limits

The readiness score bands, the per-item day rates shown beside each field, the two-day base setup, and the training day are planning rules from practice, not Esri numbers. Your real effort depends on the size of the content and how much of it already exists in a clean state. Esri can change the credit allowances, so check the pricing page before you buy. If a number here disagrees with Esri's documentation, the documentation wins.

## How to run it

Open `index.html` in any modern browser, or visit the live demo at https://janakigattu.github.io/projects/arcgis-online-organisation-setup-planner/

## What to do next

Setting up a new organisation, or untangling one that was set up in a hurry? Email Janaki at gjanaki360@gmail.com with your user count and your readiness score, and she will tell you whether the plan holds up, what to change, and what to do first. Or book a session at https://janakigattu.github.io/#book and bring the plan this page built.
