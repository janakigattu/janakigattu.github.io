# ArcGIS Enterprise Web Adaptor and Load Balancer Planner

The Portal works on the server and fails in the browser. The gap is almost always the front door: the Web Adaptor, the load balancer, or the URL they are supposed to agree on.

## What it does

Describe your deployment (Portal and hosting Server machines, extra federated sites), your Web Adaptors (Portal and Server, how many web servers, version match), your load balancer (none, Layer 4, Layer 7 passthrough, Layer 7 with SSL offload), session persistence, your public DNS name, WebContextURL and admin URL, your health check endpoints and settings, your certificate, and five readiness checks, and get:

- A readiness score out of 100, with a verdict: Ready to go live (75+), Fix the front door first (50-74), or Do not go live yet (below 50)
- Your URL map: public Portal URL, services URL, admin URL, private Portal URL, and the Portal, Server, and Web Adaptor health check URLs with the healthy answer for each
- The gaps to close, each with the fix and the effort in person-days
- A five-phase plan (Name the URLs, Place the Web Adaptors, Configure the load balancer, Set the health checks, Prove it end to end) sized to the effort, with weeks for one person and a team of two
- A ten-item printable checklist that proves the front door before go-live

Two verdict caps keep the score honest: SSL offloaded at the load balancer cannot reach Ready to go live, because ArcGIS does not support SSL offloading; and a self-signed certificate on an externally resolvable URL cannot reach Ready to go live either. Three presets: Small team, single machine (68, Fix the front door first, 3.0 person-days); Department, highly available (100, Ready to go live); Enterprise, L7 offload, self-signed cert (61, Fix the front door first, 5.5 person-days).

## How to run it

Open `index.html` in any browser. No backend, no API key, no account. Nothing you type is sent anywhere or stored anywhere.

## Sources

- Esri Community, "Planning Load Balancer Configuration for Highly Available ArcGIS Enterprise": the Web Adaptor needs redundancy to be highly available, the WebContextURL is the public URL Portal builds every item URL from, only one public DNS name is supported and changing it means redoing admin tasks, the admin URL must point at the load balancer, Layer 4 over Layer 7, no payload caching, no SSL offloading, sticky sessions by source IP
- Esri Community, "ArcGIS Enterprise Architecture using Portal, Server, RDBMS": Portal health check `https://<fqdn>:7443/arcgis/portaladmin/healthCheck?f=json` returns `{"status": "success"}`, Server health check `https://<fqdn>:6443/arcgis/rest/info/healthCheck?f=json` returns `{"success": true}`, timeout at least 5 seconds, 5 retries, 30 second interval, 3 consecutive successes before a failed node rejoins
- ArcGIS REST APIs, Health Check: the endpoint reports whether the responding machine can receive and process requests, HTTP 200 when healthy, introduced at 10.1
- Prior and next steps on this site: the High Availability Planner names the second copies, the Federated Server Planner adds the server roles, the Incident Response Playbook covers the outage, and the ArcGIS Monitor Deployment Planner watches the health checks
- Scoring weights, verdict bands, and effort estimates are planning rules from practice, not vendor numbers

## Next step

Email Janaki with your public URL, your load balancer mode, and your score: [gjanaki360@gmail.com](mailto:gjanaki360@gmail.com?subject=Web%20Adaptor%20and%20load%20balancer%20plan%20for%20my%20deployment). Or book a session: [janakigattu.github.io](https://janakigattu.github.io/).
