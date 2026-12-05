# ArcGIS Drone2Map Planner

The drone flight is the easy part. The ortho is made or lost before takeoff, in the overlap, the ground control, and the licence. Answer twelve questions about the flight, the ground control, the imagery, the processing, and the readiness, and this planner names the readiness score, the products your flight can actually produce, and the fixes that matter most.

## What it does

Pick the job under review from six types (construction site progress, stockpile volumes, infrastructure inspection, damage survey after flood or fire, crop and field mapping, quarry or landfill survey), enter the site area and the image count, then answer twelve questions across five groups: Flight (image overlap and airspace authorisation, 20 points), Ground control (control points and drone positioning, 20 points), Imagery (metadata and light and conditions, 20 points), Processing (Drone2Map licence and processing machine, 20 points), and Readiness (sharing destination, accuracy check, repeat flights, named staff, 20 points). Press Plan my drone flight.

You get a readiness score out of 100, a verdict (Ready to fly at 75 and above, Close the gaps first at 50 to 74, Plan it on paper first at 25 to 49, Start with the site, not the drone below 25), the accuracy the flight can claim (absolute or relative), a table of the six products (true ortho, digital surface model and digital terrain model, volume measurement, point cloud, textured mesh, inspection images) with which ones are available and why, the processing time and storage sized to the image count, every open gap with the fix and the effort in person-days, the three fixes that matter most in the order to work in, a four-phase plan sized to the effort with weeks for one person and a team of two, and a ten-item printable checklist. Overlap under 60 percent caps the verdict at Plan it on paper first, whatever the score says, and no control points with standard GPS caps a Ready verdict at Close the gaps first.

## The facts it stands on

- Esri, Create drone imagery products using ArcGIS Drone2Map: 2D products are orthorectified mosaics and digital surface models, 3D products are point clouds and textured meshes, ground control points ensure horizontal and vertical accuracy, a drone with RTK or PPK produces spatially accurate output without ground control, and products publish through ArcGIS Online or ArcGIS Enterprise 10.9.1 or later.
- Esri, Introducing ArcGIS Drone2Map Standard and Advanced: Standard makes 2D products (true orthos, digital surface models, digital terrain models) and Advanced adds 3D products (point clouds and textured meshes). Ground control gives absolute accuracy; without it, results carry relative accuracy only.
- Esri, Create drone imagery products using ArcGIS Pro Ortho mapping: camera self-calibration needs in-strip overlap above 60 percent and cross-strip overlap above 30 percent.
- The weights (20, 20, 20, 20, 20), the verdict bands, the two caps, the processing and storage rules (about 2 minutes per image for 2D and 4 minutes for 3D, about 15 MB raw per image, outputs about three times the raw size), the day rates, and the fix wording are planning rules from practice, not Esri numbers, and the page says so.

## Run it

Open `index.html` in any browser. No backend, no API key, no account. Nothing you type is sent or stored anywhere. Print gives a clean summary.

## Try it with Janaki

Email Janaki with your score and the product you need most: [gjanaki360@gmail.com](mailto:gjanaki360@gmail.com?subject=ArcGIS%20Drone2Map%20Flight%20Plan). Or book a session at [janakigattu.github.io](https://janakigattu.github.io/).
