# ArcGIS Enterprise Federated Server Planner

Your Portal can run alone, but it cannot do the work alone. Say which server roles the team needs, and get the federation order, the version rule for each role, and the plan to add them without breaking the deployment.

A working single-file web app. Pick the Portal version and the version of the new server sites, say whether a hosting server is designated, tick the nine server roles the team needs (additional GIS Server, Image Server for dynamic services or Raster Analytics, GeoAnalytics, GeoEvent, Notebook, Workflow Manager, Mission, Knowledge), and tick the six readiness checks, and get a readiness score out of 100, a verdict (Ready to federate, Fix the gaps first, or Not ready yet), the federation order with machines, version rule, extra store, and admin port per role, the gaps to close with the fix and the effort for each, a five-phase plan, and a ten-item printable checklist.

Four caps keep the score honest: a must-match role or the hosting server behind the Portal version, GeoAnalytics Server without a spatiotemporal big data store, Knowledge Server without a graph store, and port 7443 closed all cap the verdict at Fix the gaps first, whatever the score says. Three sample deployments are built in: a department adding Image Server and Notebook Server that scores 100, a city adding GeoAnalytics and GeoEvent that scores 80 and is capped until the spatiotemporal store is ready, and a small team federating its first extra GIS Server that scores 35.

No backend, no API key, nothing typed is sent or stored. Runs entirely in the browser.

## Live demo

https://janakigattu.github.io/projects/arcgis-enterprise-federated-server-planner/

## Sources

Esri documentation, Federate an ArcGIS Server site with your portal, Portal for ArcGIS 11.1; Esri documentation, ArcGIS Enterprise server roles, 11.3; Esri documentation, Configure servers, Portal for ArcGIS 11.3. Score weights, verdict bands, and effort estimates are planning rules from practice, not Esri numbers.

## Contact

Questions about federating servers with your Portal? Email Janaki Gattu at gjanaki360@gmail.com with the roles you need, the Portal version, and the score.
