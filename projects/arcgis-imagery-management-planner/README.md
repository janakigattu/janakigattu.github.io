# ArcGIS Imagery Management Planner

Imagery is the heaviest data most GIS teams own, and the easiest to serve badly. The wrong service type turns a fast basemap into a slow download, or locks the bands your analysts need behind a three-band picture. This planner picks the serving pattern, sizes the storage, and prices the build before you publish a single scene.

## What it does

Describe your imagery collection (type, scene count, average scene size, bands, refresh cadence, what users need to do with it, audience, hosting) and tick five ready checks. You get:

- The recommended serving pattern (tile cache, tiled imagery, or dynamic image service) with the reasoning, line by line
- Storage to plan for: source imagery, served copy, and the total
- A build effort estimate in person-days, with calendar weeks for one person and for a team of two
- A readiness score out of 100 with a verdict (Ready to build / Build after the prep / Decide the scope first)
- The flags that set the schedule, and the gaps to close before the build, each with its fix
- A five-phase plan sized to the estimate, and a ten-item printable checklist

Three presets: County aerial program (120 scenes, 8 GB a scene, 4 bands, yearly refresh, analysis, 21.4 days), Small city drone survey (40 scenes, quarterly refresh, 17.8 days), State satellite archive (600 scenes, monthly refresh, dynamic service, 60 days).

## How it works

A single self-contained `index.html`. No backend, no API key, nothing leaves the browser. The serving pattern follows Esri's published imagery workflows: a tile cache for three-band, 8-bit visualisation; tiled imagery in Cloud Raster Format when the bands and pixel values must survive for analysis; a dynamic image service when processing happens on the fly. Storage factors (tile cache 2.5x source, tiled imagery 1.2x, dynamic 1.15x) and effort rates are planning rules from practice, labelled as such on the page, not Esri numbers.

## Sources

- Common cloud-based image management workflows, Esri: https://doc.arcgis.com/en/imagery/workflows/best-practices/cloud-based-image-management-workflows.htm
- Serving imagery, Esri: https://doc.arcgis.com/en/imagery/workflows/standard-workflow/overview/overview-serving-imagery.htm
- Manage medium-resolution satellite imagery, Esri: https://doc.arcgis.com/en/imagery/workflows/resources/managing-medium-resolution-satellite-data.htm
- Manage high-resolution satellite imagery, Esri: https://doc.arcgis.com/en/imagery/workflows/resources/managing-high-resolution-satellite-imagery.htm

## Run it

Open `index.html` in a browser, or visit the live page at https://janakigattu.github.io/projects/arcgis-imagery-management-planner/

## Call to action

Plan the imagery with someone who has run the collections: email Janaki Gattu at gjanaki360@gmail.com with the collection type, the pattern, and the storage total, or book a session at https://janakigattu.github.io/#book
