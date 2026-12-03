# ArcGIS Enterprise Geocoding Service Planner

An address that does not match is a customer, a parcel, or a work order the map cannot find.

A working single-file web app: say what reference data, locator, and match quality you need, and get a geocoding readiness score out of 100, the match rate to expect, the credit cost, the gaps to close, a four-phase plan, and a printable checklist. Three sample teams, Clear all, and Print.

Built from Esri documentation: locators are the main tool for geocoding, every geocode service needs a locator, a locator shared from ArcGIS Pro to an Enterprise portal also publishes a geocode service to the federated Server, and from Pro 2.4 a geocode service can be published directly to a stand-alone Server. Minimum match score is 60 by default and applies to batch geocoding, 80 to 99 is generally a good match, spelling sensitivity is 80 by default, and StreetMap Premium locators need the extension authorised on Server and in Pro. The credit rate, 40 credits per 1,000 geocodes, comes from the ArcGIS Online Credit Estimator on this site.

Runs entirely in the browser. No backend, no API key, no account, nothing typed is sent or stored. Score weights, verdict bands, effort estimates, and match rates are planning rules from practice, not vendor numbers.

## How to run it

Open `index.html` in any browser. No build step, no server needed.

## What to do next

Email Janaki with the reference data you have, the addresses a month, and the score: [gjanaki360@gmail.com](mailto:gjanaki360@gmail.com?subject=Geocoding%20service%20plan). Or [book a session](https://janakigattu.github.io/#book) and work through the reference data together.
