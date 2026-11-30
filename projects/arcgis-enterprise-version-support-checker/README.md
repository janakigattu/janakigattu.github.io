# ArcGIS Enterprise Version Support Checker

Two ArcGIS Enterprise versions retire on December 1, 2026. This checker tells you whether yours is one of them, how many days of support you have left, which retired features force the 11.5 stop on your upgrade, and the exact path to a supported release.

## What it does

Pick your version (10.7.1 or earlier through 12.2) and your target (11.5, 12.1, or 12.2), tick what the deployment still uses, and get:

- The support status of your version, with the published dates: release, end of general availability, end of extended support, and end of life
- The days left until the end of life, counted from today
- A verdict: Already on the latest, Safe for now, Plan the upgrade, Plan the upgrade this quarter, or Upgrade now
- The upgrade path in order, from Esri's direct-upgrade table for 12.2
- The 11.5 stop, when it applies: the five items retired at 12.0 (Web AppBuilder, Map Viewer Classic, Configurable Apps, the tile cache data store, ArcGIS Insights) force a stop at 11.5 to migrate them first
- Warnings for items retired at earlier versions, each with the version and the fix
- A ten-item printable checklist in upgrade order

Three presets: Still on 11.2 (retires in two days, Web AppBuilder in use), On 11.5 the safe LTS (direct to 12.2), and On 10.9.1 (mature support, tile cache data store in use).

## Facts behind it

Dates are from Esri's Product Life Cycle Support Policy, checked 29 Nov 2026. The end dates for 12.1 and 12.2 come from Esri's lifecycle rule (long-term support four years, short-term support one year), not from a published date, and the page says so plainly. The direct-upgrade table is Esri's published table for 12.2: 11.1, 11.3, 11.5, 12.0, and 12.1 upgrade directly to 12.2; 11.0, 11.2, and 11.4 upgrade to 12.1 first; 10.8 to 10.9.1 upgrade to 11.5 first; 10.7 to 10.7.1 upgrade to 11.3 first.

## How to run it

Open `index.html` in any browser. No backend, no API key, nothing you type is sent or stored.

## Next steps

The ArcGIS Enterprise Upgrade Planner prices the move this checker recommends. The WebGISDR Backup and Recovery Planner plans the backup before you upgrade. The ArcGIS Monitor Deployment Planner watches the deployment after it.

## Contact

Email Janaki Gattu at gjanaki360@gmail.com with your version, your target, and the retired features you ticked, or book a session at https://janakigattu.github.io/.
