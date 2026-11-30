# ArcGIS Enterprise High Availability Planner

One machine is not a deployment, it is a countdown. Say how many machines each part of your ArcGIS Enterprise deployment has, and this planner names the single points of failure, the fix for each one, and what it costs to close them.

## What it does

Enter the machine counts for Portal, the hosting Server site, and the relational data store, tick the extra stores in use and whether each one has its standby copy or cluster, and say what the network, storage, and failover testing look like. The planner returns:

- A high availability readiness score out of 100: Portal 25, hosting Server 20, data stores 20, network and storage 20, failover testing 15.
- A verdict: Highly available at 85 or above, One failure away at 50 to 84, Single point of failure below 50.
- Every single point of failure, named, with why it takes the deployment down.
- The gaps to close in order, each with the fix and the effort in person-days.
- An effort estimate and a five-phase plan, plus a six-step failover test plan and a ten-item printable checklist.

Three presets are built in: a small single machine deployment (8 out of 100), a department base deployment (68 out of 100, Portal still the single point of failure), and an enterprise highly available deployment (100 out of 100).

## The rule the planner enforces

A deployment that has never tested its failover cannot score Highly available, however many machines it has. If the score reaches 85 but the failover was never tested, the verdict drops a band to One failure away, and the page says why.

## What high availability does not cover

High availability is designed for one data center or cloud region. It protects against one machine failing, not against a data center failing. For a second site you need disaster recovery: a WebGISDR export and restore, or a replicated deployment. It also does not protect against a deleted item, a bad edit, or a corrupt database. Only a tested backup does that. The page says so plainly, and links to the WebGISDR Backup and Recovery Planner.

## Sources

- Esri, Configure a highly available portal (two Portal machines, load balancer first, shared content directory on a file server, system database replication, the two architecture patterns).
- Esri, Configure highly available ArcGIS Enterprise (high availability is designed for one data center or cloud region, not across data centers; Server sites share a configuration store and server directories on a highly available file server, with a load balancer health check).
- Esri, Add machines to an ArcGIS Data Store type (relational store is always primary-standby, standby promoted on failure; tile cache store in primary-standby or cluster mode; spatiotemporal store always cluster mode with an odd number of machines; object store as one machine or a cluster of three or more).

The effort estimates, the score weights, and the verdict bands are planning rules from practice, not Esri numbers, and the page says so where they are used.

## How to run it

Open `index.html` in a browser. No backend, no API key, nothing you type is sent or stored. Print button included.

## Related tools on this site

- ArcGIS Enterprise Sizing Estimator: sizes the machines.
- ArcGIS Enterprise Data Store Planner: names the stores.
- WebGISDR Backup and Recovery Planner: plans the backup that high availability does not replace.
- ArcGIS Enterprise Incident Response Playbook: the page to open when the failover does not work.

## Call to action

Email Janaki Gattu with your score and the first single point of failure on the list: gjanaki360@gmail.com. She will tell you which fix to do first and what the second copy of each component costs before you buy it.
