# ArcGIS Enterprise Geoprocessing Service Planner

A Python tool that runs fine on your desktop can still bring a server to its knees. The service is where a good tool earns its keep, or where one long job blocks every other user.

## What it does

Describe one tool and answer thirteen checks, and get the service configuration, a readiness score out of 100, a publish verdict (Ready to publish, Fix the gaps first, or Not ready yet), the gaps to close with the fix for each, the answers that still need a real answer, the work to close the gaps in person-days and weeks, a three-phase plan sized to that work, and a ten-item pre-publish checklist in the order to work in.

The configuration it computes from your numbers:

- **Execution mode:** synchronous only when the longest run is five seconds or less, asynchronous for everything longer, and synchronous for a print service shared to a portal, which Esri requires. A result map service only works with an asynchronous service, so a map output switches a quick job to asynchronous.
- **Instances per machine:** minimum 1, or 2 when four or more users hit the service at peak; maximum is the peak user count, capped at 10.
- **Maximum usage time:** the longest run times 1.5, rounded up to the minute, never below the 600-second default.
- **Maximum wait time:** 60 seconds, or 120 when peak users outnumber the maximum instances.
- **Result map service and maximum records:** required when the client gets a map image, recommended when more than 1,000 features come back, and the record cap is set to 0 when only the map image goes back.

It covers the four places a geoprocessing service fails:

- **Tool readiness (35 points):** the tool runs clean in Pro with the same inputs, no hard-coded paths, parameters validated, and third-party packages installed in the server Python on every machine.
- **Data and registration (25 points):** the data is registered with the server, the output is writable by the ArcGIS Server account, and uploads and extents are limited.
- **Service settings (20 points):** the execution mode fits the run time, the usage timeout covers the longest run, and the maximum records returned is set deliberately.
- **Operations (20 points):** the message level is Error or Warning in production, a full test run was done on staging, and someone watches the jobs directory and the service logs after publish.

One rule overrides the score. If the tool does not run clean in ArcGIS Pro with the same inputs it will get from the service, the verdict is Not ready yet whatever the score says, because a tool that fails on the desktop fails on the server.

Three presets: a nightly address cleanup that scores 100 and is ready to publish, a parcel buffer web tool at 77 that needs its settings fixed first, and a print service at 64 that is synchronous by rule but has hard-coded paths and no staging test.

## How to run it

Open `index.html` in any browser. No backend, no API key, nothing is sent or stored.

## Sources

- Geoprocessing service settings: Parameters, ArcGIS Server documentation for ArcGIS Enterprise (synchronous jobs typically five seconds or less, a result map service only with an asynchronous service)
- Geoprocessing service settings: Pooling and Processes, ArcGIS Server documentation for ArcGIS Enterprise (600-second default usage time, 60-second default wait time, instances per machine, high isolation only)
- Web tool and geoprocessing service settings, ArcGIS Pro (web tools shared to a federated portal, default execution type asynchronous, default minimum 1 and maximum 2 instances)
- Publishing additional services for printing, ArcGIS Enterprise (print services to be used with Portal for ArcGIS must be synchronous)

## Next step

Email Janaki at gjanaki360@gmail.com with the tool, the score, and the first gap, or book a session and bring the tool that needs to become a service.
