# ArcGIS Tile Cache Estimator

A tile cache is cheap until the last level. Each level quadruples the tiles, so the deepest level you pick decides the bill, not the size of the area.

## What it does

Enter the area to cache (square kilometres), the latitude, the shallowest and deepest levels, what is on the map, the tile format, and the build rate, and get:

- The tile count and storage for every level, in a table with the scale, resolution, and tile width at each level
- The total tiles and total storage, plus the planned total with the 10 percent compact-cache overhead
- The build time at your tiles-per-minute rate and machine count
- The deepest level's share of the whole cache, and the flags that set the schedule (over a million tiles, a deepest level over half the cache, the wrong format for the content, level 19, a large area at deep levels)
- A verdict: Cache it all, Cache it and watch the deepest level, or Cache the top levels only
- A ten-item build checklist and a printable estimate

Three presets fill the form: a city street map (Sacramento, 259 sq km, levels 10 to 17, PNG32), a county basemap (Sacramento County, 2,574 sq km, levels 8 to 16, PNG32), and a statewide imagery overview (California, 423,970 sq km, levels 6 to 12, JPG).

## How it works

The tile counts use the ArcGIS Online/Bing Maps/Google Maps tiling scheme: 256 by 256 pixel tiles, levels 0 to 19, Web Mercator. At level 0 the whole world is one tile at 156,543.03 metres per pixel and 1:591,657,528; each level halves the resolution and quadruples the tile count. A tile at level z covers 40,075 times cos(latitude), divided by 2 to the power of z, km across. Partial tiles at the edge of the area count as whole tiles, because a cache stores whole tiles.

Per-tile sizes (PNG32 25 KB, PNG8 12 KB, JPG 12 KB, MIXED 18 KB), the build rate (1,000 tiles a minute per machine), and the 10 percent compact-cache overhead are planning rules from practice, not Esri numbers. Every rate is editable on the page. Confirm the final size with ArcGIS Pro's Manage Tile Cache estimate before you commit disk.

## Sources

- Esri, Configure a web tile layer (ArcGIS Pro documentation): the tiling scheme, 256 by 256 pixel tiles, scale levels 0 to 23, PNG by default for vector-only layers and MIXED where raster is present.
- The level-of-detail table (level 0 at 156,543.033928 metres per pixel and 1:591,657,527.591555, halving at each level) is the same scheme, as published on every cached ArcGIS service.

## How to run it

Open `index.html` in a browser. No server, no API key, no account, and nothing you enter leaves the page. Print the estimate with the Print button.

## Next step

Price the cache with someone who has built them: email Janaki Gattu at gjanaki360@gmail.com with the area, the levels, and the total storage, or book a session at https://janakigattu.github.io/#book.
