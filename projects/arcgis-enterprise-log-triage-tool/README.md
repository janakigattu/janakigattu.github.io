# ArcGIS Enterprise Log Triage Tool

The log already knows what broke. Paste the lines from Portal, Server, or the Data Store and get the component, the likely cause, and the fix, plus exactly what to send Esri Support.

## What it does

- Paste log lines, or pick one of three sample sets: Portal sign-in failing, Server will not start after a patch, Data store read-only.
- Twelve patterns match the words the logs actually use: port already in use, data store read-only and disk thresholds, service failed to start, database connection failed, certificate expired or not trusted, token invalid or expired, federation failed, licence expired, out of memory, WebGISDR backup or restore failed, publishing failed, access denied.
- Every match names the component, the severity (SEV-1, SEV-2, SEV-3), the likely cause, and the fix in order. Unmatched lines are listed separately with the guidance to raise the log level to DEBUG and reproduce the failure.
- A "Where the logs live" table gives the default Windows and Linux paths for Portal, Server, and the Data Store, and how to query each one. Logs are kept about 90 days by default.
- Print button for the triage result.

## Facts used

- Portal logs default to C:\arcgisportal\logs on Windows and &lt;install&gt;/usr/arcgisportal/logs on Linux; Server logs to C:\arcgisserver\logs and /arcgis/server/usr/logs; Data Store entries appear inside the Server logs. Queried from the Portal Administrator Directory (Logs, Query) or Server Manager (Logs, Query). Esri Support knowledge base on debug-level log files and Esri documentation on portal log settings.
- Data store disk thresholds (below 10 GB warnings, below 5 GB read-only) are the same figures the Sizing Estimator uses.
- Severity bands, fix wording, and the sample log lines are planning rules from practice, not Esri numbers, and the samples are invented lines in the shape real logs take.

## How to run it

Open `index.html` in any browser. No backend, no API key, nothing pasted is sent or stored anywhere.

## Related tools

- ArcGIS Enterprise Troubleshooting Agent: the symptom-first view, when you have a symptom and no log lines yet.
- ArcGIS Enterprise Incident Response Playbook: the runbook for the outage itself.
- WebGISDR Backup and Recovery Planner: where the rollback version comes from.

## Reach Janaki

Email Janaki with the component the triage named and the first line that matched: gjanaki360@gmail.com. Or book a session at janakigattu.github.io.
