# ArcGIS Enterprise Data Store Planner

Five data store types, five different minimums, one shared disk. This planner names the stores your deployment actually needs, the machines, the minimum RAM, and the disk, before the first layer goes read-only.

## What it does

Pick your ArcGIS Enterprise version (10.9.1 through 12.2), tick what the team will publish and use, say how much data each one holds, pick one machine per type or a shared machine, and tick the three readiness checks, and get:

- The data store types you need, with what each one holds and why: relational for hosted feature layers, tile cache for hosted scene layers, spatiotemporal for GeoEvent feeds and location sharing, graph for knowledge graphs, object for video layers and cached query responses
- A per-store table: minimum free RAM, and the disk on its machine (13 GB install, plus the empty store, plus your data)
- Totals: machines, minimum free RAM, and disk
- The version gates: the object store needs 11.0 or later, the graph store needs 10.9 or later, and the tile cache data store retires at 12.0, so scene caches move to the object store from there
- A readiness score out of 100 with a verdict (Ready to configure at 75+, Close the gaps first at 50-74, Not ready yet below 50)
- The gaps to close, each with the fix, an effort estimate in person-days with weeks for one person and a team of two, a five-phase plan, and a ten-item printable checklist

Three presets: Small team (11.5, hosted features only, 100/100, 2 machines, 24 GB RAM, 49 GB disk), Department (11.5, features, scenes, and GeoEvent on one machine, 62/100, 1 machine, 32 GB RAM, 256 GB disk), and Enterprise (10.9.1, all five stores, 70/100, the object store blocked until the version moves to 11.0).

## Facts behind it

Store types and what each stores are from Esri's ArcGIS Data Store documentation. Minimum free RAM per type on its own machine (relational 8 GB, spatiotemporal 16 GB, tile cache 8 GB, graph 32 GB, object 16 GB with 32 GB recommended for better performance), the 13 GB install disk, and the empty store sizes (relational 2.5 GB, spatiotemporal 200 MB, tile cache 1 MB, graph 100 MB, object 500 MB) are from Esri's ArcGIS Data Store 11.5 system requirements, checked 29 Nov 2026. The object store first appears in the 11.0 documentation and is absent from the 10.9.1 system requirements; the graph store appears in the 10.9.1 requirements and is absent from the 10.8 requirements. The tile cache data store retirement at 12.0 is from Esri's deprecations table. The low-disk behaviour (warnings below 10 GB free, read-only or shutdown below 5 GB free) is from Esri's data store documentation. The effort estimate and the score weights are planning rules from practice, not Esri numbers, and the page says so.

## How to run it

Open `index.html` in any browser. No backend, no API key, nothing you type is sent or stored.

## Next steps

The ArcGIS Enterprise Sizing Estimator sizes the machines this planner counts. The WebGISDR Backup and Recovery Planner plans the backup for the stores. The ArcGIS Enterprise Version Support Checker dates the version the gates depend on.

## Contact

Email Janaki Gattu at gjanaki360@gmail.com with your version, what the team will publish, and the score, or book a session at https://janakigattu.github.io/.
