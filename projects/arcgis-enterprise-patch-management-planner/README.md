# ArcGIS Enterprise Patch Management Planner

A patch is a small upgrade with the same stakes. Patch in the wrong order, skip the backup, and a Tuesday fix becomes a Thursday outage.

Say which version you run, which patches are waiting, and what is ready, and this planner scores your patch readiness out of 100, names the component order to patch in, prices the downtime against your maintenance window, and lays out a printable checklist.

## What it does

- A readiness score out of 100: patch currency 30, staging 20, backup 15, window and users 15, four checks 20.
- A verdict: Patch in the next window at 75 and above, Patch after the prep at 50 to 74, Do not patch yet below 50. A security patch waiting more than 30 days caps the verdict at Patch after the prep, however high the score.
- The patch order in Esri's component order, with a restart after each component, plus the standby-first note for highly available deployments and the rolling note for Kubernetes.
- A downtime estimate against the maintenance window, with a pass or fail, sized by deployment pattern and component count.
- The gaps to close before the window, each with the fix and the effort in person-days, and a three-phase patch plan with weeks for one person and a team of two.
- A ten-item printable checklist, and advice per patch kind: security, cumulative bundle, single defect, or operating system patch.

## Facts it stands on

- Esri Architecture Center, Upgrades and patching, checked 30 Nov 2026: patches are cumulative and can generally be rolled back; most patches restart the component and cost a short outage; patching one component affects others, so combine patches into one window in a planned order; apply all ArcGIS Enterprise patches as they are released.
- Esri documentation, Operational best practices for Portal for ArcGIS: plan regularly scheduled maintenance windows, notify users with a Portal banner, and install patches on tiered environments (dev, staging, production) before production.
- The downtime, the score weights, and the effort estimates are planning rules from practice, not Esri numbers, and the page says so where they are used.

## How to run it

Open `index.html` in a browser. No backend, no API key, nothing you type is sent or stored.

## Next steps on the portfolio

- ArcGIS Enterprise Upgrade Planner: the version jump this patching keeps you ready for.
- WebGISDR Backup and Recovery Planner: plans the backups this patching rolls back to.
- ArcGIS Enterprise Disaster Recovery Drill Planner: proves the backup restores before the patch window needs it.

## Call to action

Email Janaki with the version, the patch readiness score, and the oldest patch, or book a session and bring the patch list: gjanaki360@gmail.com, https://www.linkedin.com/in/janaki-gis-enterprise
