# ArcGIS Enterprise on Kubernetes Deployment Planner

Kubernetes will happily schedule your organisation onto a cluster that cannot run it. Count the nodes, name the storage, and check the certificates first, and the deployment takes an afternoon instead of a month.

## What it does

Pick the platform, ArcGIS Enterprise version, availability profile, performance tier, and node shape, enter the data to store, and tick the readiness checks, and get:

- The node count and shape for the profile, with the cluster CPU and memory totals
- The Kubernetes version range for the release and the storage class for the platform
- Storage to plan for, from the data entered plus headroom and a system allowance
- A readiness score out of 100, with a verdict: Ready to deploy (75+), Deploy after the prep (50-74), or Decide the platform first (below 50, or when no platform is chosen)
- The gaps to close, each with the fix
- A five-phase plan sized to the effort in person-days, with weeks for one person and a team of two
- A ten-item printable checklist
- Three presets: Small team dev on AKS, Department production on EKS, Enterprise HA on GKE

The node counts, CPU and memory totals, Kubernetes version ranges, and storage classes come from Esri's published system requirements for ArcGIS Enterprise on Kubernetes 12.0 and 12.1. Effort estimates, the 50 GB system storage allowance, the 10% storage headroom, and the score weights are planning rules from practice, not Esri numbers.

## How to run it

Open `index.html` in any browser. No backend, no API key, no account. Nothing you type is sent anywhere or stored anywhere.

## Sources

- Esri, ArcGIS Enterprise on Kubernetes 12.0 system requirements (enterprise-k8s.arcgis.com): architecture profiles, node minimums, storage, cloud-store reductions
- Esri, ArcGIS Enterprise on Kubernetes system requirements (doc.esri.com): 12.1 availability and performance profiles, Kubernetes 1.33 to 1.35
- Esri, What is new in ArcGIS Enterprise 12.1 on Kubernetes (esri.com blog): supported platforms, Karpenter, Helm
- Esri, Prepare the cluster (doc.esri.com): namespace, resource quota, network requirements
- Related tools on the portfolio: ArcGIS Enterprise Sizing Estimator, Federated Server Planner, Data Store Planner, High Availability Planner, Upgrade Planner, Version Support Checker

## Next step

Email Janaki with your platform, your availability profile, and your score: [gjanaki360@gmail.com](mailto:gjanaki360@gmail.com?subject=ArcGIS%20Enterprise%20on%20Kubernetes%20deployment%20plan). Or book a session: [janakigattu.github.io](https://janakigattu.github.io/).
