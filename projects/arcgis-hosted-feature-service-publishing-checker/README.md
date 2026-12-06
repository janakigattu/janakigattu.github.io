# Hosted Feature Service Publishing Checker

The publish button is the easy part. The data preparation is the work, and the service tells you about the part you skipped the first time a user opens the map.

## What it does

Answer the checks for one hosted feature service and get a readiness score out of 100, a verdict (Ready to publish, Fix the gaps first, or Not ready yet), the gaps to close with the fix for each, the answers that still need a real answer, and a ten-item pre-publish checklist in the order to work in.

It covers the three places a publish fails:

- **Data readiness (40 points):** Global IDs, editor tracking, archiving or versioning, every layer from the same geodatabase configured the same way, attachments and relationship classes keyed on Global ID.
- **Publishing settings (30 points):** capabilities that match what the service must do, sync turned on when the work goes offline, and the maximum record count checked against the feature count.
- **Sharing, item details, and data quality extras (30 points):** sharing set first, complete item details, configured pop-ups, domains and subtypes, clean field names, no raster or BLOB fields.

Two rules from Esri documentation are built in. If the work goes offline and the data has no Global IDs, or is neither versioned nor archived, the verdict is Not ready yet whatever the score says, because sync cannot be enabled on that data at all. And if the layer holds more features than the maximum record count, the map draws only the first batch, so the checker names the shortfall and the fix.

Three presets: a small hosted layer that scores 100 and is ready to publish, a field editing service that is blocked on archiving, and a large public layer whose one number is too big.

## How to run it

Open `index.html` in any browser. No backend, no API key, nothing is sent or stored.

## Sources

- Prepare data for use in offline feature services, ArcGIS Pro documentation (doc.esri.com)
- Feature Layer, ArcGIS REST APIs, maxRecordCount (developers.arcgis.com)
- Server configuration details, Portal for ArcGIS (enterprise.arcgis.com)

## Next step

Email Janaki at gjanaki360@gmail.com with the publish target, the score, and the first blocker, or book a session and bring the service that keeps failing to publish cleanly.
