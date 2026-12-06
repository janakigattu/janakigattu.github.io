# Utility Network Subnetwork Planner

A subnetwork only exists once a controller is set. This planner turns the subnetwork design into a plan before the first trace runs: the tiers, the controllers, the update routine, and the work to close the gaps.

## What it does

Pick the domain (electric, water, gas, wastewater, telecom, or stormwater), the tier definition (partitioned or hierarchical), and count the tiers, subnetworks, controllers, and editors, then answer thirteen checks and get a readiness score out of 100, a verdict (Ready to build, Fix the gaps first, or Not ready yet), the gaps to close with the fix for each, the answers that still need a real answer, the subnetwork counts (subnetworks per tier, controllers per subnetwork, subnetworks per editor, and any controller shortfall), the work to close the gaps in person-days and weeks for one person and a team of two, a three-phase plan sized to that work, and a ten-item printable pre-build checklist in order.

It covers thirteen checks in four groups:

- **Tier design (30 points):** tier definition chosen (8), tiers match the domain (8), topology type set per tier (7), tier names documented (7).
- **Controllers (30 points):** every subnetwork has a controller (10), terminal set (10), controller list complete (10).
- **Validation and updates (25 points):** update subnetwork policy set (9), validate before tracing (8), invalid handling owned (8).
- **Diagrams and operations (15 points):** diagram templates planned (5), names unique across the network (5), named traces per tier (5).

One rule is built in from the documentation itself. A subnetwork is created by setting a controller: without one, the verdict stays at Not ready yet whatever the score says, because a subnetwork with no controller does not exist.

Three presets: a small water district with 3 tiers and 12 subnetworks that scores 94 and is ready to build, a mid-size electric utility with 4 tiers and 85 subnetworks that scores 80 and has one gap to close, and a large enterprise building its first utility network with 240 subnetworks that scores 38 and is not ready yet.

## How to run it

Open `index.html` in any browser. No backend, no API key, nothing is sent or stored.

## Sources

- Subnetworks, Update subnetworks, and Subnetwork life cycle, ArcGIS Pro documentation (what a subnetwork is, the dirty and clean and invalid statuses, and the seven steps of an update)
- Managing Electric Networks: Creating Subnetworks and Managing Water Networks: Creating Subnetworks, Esri blog (the electric and water tier sets)
- Import a subnetwork controller, ArcGIS Pro documentation (loading controllers in bulk from CSV)
- Janaki Gattu, ArcGIS Utility Network: Modernise the Model Before You Migrate the Data, LinkedIn article (settle what the network is for before choosing the loading method)
- Prior steps on this site: Utility Network Tracing Demo, Utility Network Migration Planner

## Next step

Email Janaki at gjanaki360@gmail.com with the domain, the score, and the first gap, or book a session and bring the network that needs subnetworks.
