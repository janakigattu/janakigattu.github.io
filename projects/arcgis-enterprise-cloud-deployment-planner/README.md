# ArcGIS Enterprise Cloud Deployment Planner

Moving Enterprise to the cloud is not a lift and shift. It is a deployment choice, a database choice, and a cost choice, and they are all made before the first template runs.

## What it does

Say which cloud you are on, how you want to run Enterprise there, and what is already in place, and get a cloud deployment readiness score out of 100, the verdict, the reference architecture for your combination, the managed services to use, the gaps to close, and a phased deployment plan with a person-day estimate and a printable checklist.

## How it works

- **The cloud and the deployment:** cloud provider (AWS, Azure, Google Cloud), approach (classic virtual machines or Kubernetes), pattern (single machine, base, highly available), availability needed (business hours, extended hours, 24/7), Enterprise version (11.0 to 12.0), starting point (greenfield or moving an on-premises deployment), geodatabase (managed database service or self-managed on a VM), object store (cloud object store or file server).
- **What is already in place:** ten checks in three groups: foundations (4), data (3), operations (3).
- **Score out of 100:** cloud fit 25, pattern fit 20, data 25, readiness checks 30 (3 points each).
- **Verdicts:** Ready to deploy in the cloud at 75 and above, Deploy one pattern first at 50 to 74, Close the gaps first at 25 to 49, Not ready yet below 25.
- **Two caps keep the score honest:** with no licence files for the chosen version the verdict caps at Close the gaps first, because there is nothing to deploy. With Kubernetes chosen and no Kubernetes skills on the team the verdict caps at Deploy one pattern first, because a Kubernetes deployment stalls at the first template without them. The caps apply least strict first, so when both bite the stricter one wins and both notes are shown.
- **Effort:** 5 days for the landing zone, plus the gap days, plus 3 days for moving an on-premises deployment, plus 2 days for Kubernetes, split across four phases.

Three presets: AWS HA, ready (100, Ready to deploy in the cloud, 0 gaps, 8.0 person-days); Azure department, halfway (53, Deploy one pattern first, 8 gaps, 20.0 person-days); Google, starting from scratch (18, Not ready yet, 14 gaps, 28.0 person-days). Clear all gives 58, Close the gaps first (the licence cap fires with no checks ticked), 12 gaps, 20.0 person-days.

## Facts it stands on

- AWS: Esri CloudFormation templates (arcgis-enterprise-allinone.template.json for a single machine, arcgis-enterprise-ha.template.json for HA), S3 bucket as the object store (the 11.5 HA template always creates one), Application Load Balancer, Cloud Builder CLI for AWS.
- Azure: ArcGIS Enterprise Cloud Builder for Microsoft Azure wizard, which exports an ARM template (azuredeploy.json) for repeatable deployments, and Azure App Gateway in place of an IIS VM and Web Adaptors.
- Kubernetes: ArcGIS Enterprise on Kubernetes runs on Amazon EKS, Azure Kubernetes Service (AKS), and Google Kubernetes Engine (GKE), on a separate annual subscription licence, and is intended for teams familiar with running containerised applications.
- Managed databases: Amazon RDS for PostgreSQL, Aurora PostgreSQL, Azure Database for PostgreSQL (Flexible Server), Azure SQL Database, and Google Cloud SQL for PostgreSQL are supported. Only PostGIS spatial types work in a database service, and the geodatabase is created with the Enable Enterprise Geodatabase tool.
- Google Cloud has no Esri deployment tooling for classic VMs: Chef cookbooks or PowerShell DSC install the software on Compute Engine VMs, and the build is manual.
- Score weights, verdict bands, and effort estimates are planning rules from practice, not Esri numbers, and the page says so.

## How to run it

Open `index.html` in a browser. No backend, no API key, no account. Nothing typed is sent or stored.

## Call to action

Email Janaki with your cloud, your pattern, and your score: [gjanaki360@gmail.com](mailto:gjanaki360@gmail.com?subject=ArcGIS%20Enterprise%20in%20the%20cloud%20for%20my%20team). Or book a session on the portfolio home page.
