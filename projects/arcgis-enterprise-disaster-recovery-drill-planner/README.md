# ArcGIS Enterprise Disaster Recovery Drill Planner

A backup you have never restored is a hope, not a plan.

Pick the failure you are drilling for, say when the last WebGISDR export was taken and when a restore was last tested, and this planner scores your drill readiness out of 100, prices the restore against your RTO, prices the data loss against your RPO, and lays out a five-phase drill plan with a printable checklist.

## What it does

- Six drill scenarios: data centre loss, ransomware, accidental delete, corrupt relational data store, backup file corrupt or missing, standby site failure.
- A readiness score out of 100: backup recency 25, restore tested 25, standby 15, coverage 20, five checks 15.
- A data loss window against your RPO, and a restore time estimate against your RTO, each with a pass or fail.
- The gaps to close before the drill, each with the fix and the effort in person-days.
- A five-phase drill plan sized to the effort, with weeks for one person and a team of two.
- Six pass or fail checks the drill must meet, and a ten-item printable checklist.

## Facts it stands on

- WebGISDR restore rules from Esri's documentation, checked 30 Nov 2026: the restore target must be at the same version and the same operating system as the backup; anything created since the last export is lost; map and tile service caches, referenced data sources, and spatiotemporal big data store backups are not in the WebGISDR export and are restored separately; a restore to a standby site needs the same Web Adaptor URL and the same services URL as production; an incremental restore needs the last full backup plus the last incremental.
- The restore times, the score weights, and the effort estimates are planning rules from practice, not Esri numbers, and the page says so where they are used.

## How to run it

Open `index.html` in a browser. No backend, no API key, nothing you type is sent or stored.

## Next steps on the portfolio

- WebGISDR Backup and Recovery Planner: plans the backups this drill restores from.
- ArcGIS Enterprise Incident Response Playbook: what to do when the failure is real, not a drill.
- ArcGIS Enterprise High Availability Planner: names the single points of failure the drill has to survive.

## Call to action

Email Janaki with the scenario, the drill readiness score, and the first gap, or book a session and bring the last export date: gjanaki360@gmail.com, https://www.linkedin.com/in/janaki-gis-enterprise
