# ArcGIS Parcel Fabric Planner

**The parcel polygons look fine on the map. The trouble starts when the next subdivision arrives and nobody can say which record created the parcel it splits.** This planner scores a parcel fabric before it is built, names the fabric design, and writes the plan to build it.

## What it does

Pick the one job the fabric does, name the source data, count the parcels, say how much of the record set is digitised, choose the migration approach and the COGO state, say whether the geodatabase is branch versioned, and tick ten readiness checks. The planner returns:

- A readiness score out of 100 (the job 5, source data 25, fabric design 20, publish and operate 20, readiness checks 30) and a verdict: Ready to build the fabric, Close the gaps first, Model it on paper first, or Start with the record, not the tool.
- Two verdict caps that keep the score honest: no records digitised caps the verdict at Model it on paper first, and no branch versioning caps a Ready verdict at Close the gaps first.
- The fabric design: parcel count and source, records state, migration approach, COGO dimensions, branch versioning, publish state, database, topology, and data store registration.
- The gaps to close, heaviest first, each with the fix and the effort in person-days, a four-phase plan with weeks for one person and a team of two, and a ten-item printable checklist.

Three presets: County tax parcels, ready (100, Ready to build the fabric); Subdivision editing, half built (59, Close the gaps first); Utility easements, from scratch (5, Start with the record, not the tool). Clear all resets to an empty state.

## How to run it

Open `index.html` in any browser. No backend, no API key, no account. Nothing typed leaves the page. Print prints the plan.

## Facts it is built on

- The parcel fabric is a records-driven system: parcel data is recorded on documents such as plans, plats, deeds, and records of survey, parcel features are associated with the record that created them, and the fabric preserves historic and parent parcels so lineage can be tracked in both directions. (Esri, Parcel fabric data model)
- A parcel fabric is created in a feature dataset, only one parcel fabric can exist in a feature dataset, and the parcel fabric supports the branch versioning type only. The Create Parcel Fabric tool creates the fabric and its associated feature classes, and the Add Parcel Type tool adds a parcel type. (Esri, Create a parcel fabric)
- The Upgrade ArcMap Parcel Fabric tool creates an ArcGIS Pro parcel fabric in a feature dataset and transfers data from an ArcMap parcel fabric, by parcel type, without changing the existing fabric. Enterprise geodatabases must support branch versioning and be in a supported DBMS (SQL Server, Oracle, or PostgreSQL); the source and target must share a spatial reference, and the upgrade runs on the default version. (Esri, Upgrade an ArcMap parcel fabric)
- Before publishing, the geodatabase connection is set to Branch, the feature dataset is registered as branch versioned, parcel topology must be enabled, and the geodatabase is registered as a data store. The portal account publishing the fabric must have privileges to publish content. (Esri, Workflow: Prepare and publish a parcel fabric)
- A least-squares adjustment evaluates and improves the spatial accuracy of parcel points. A consistency check uses a free-network adjustment to check dimensions for blunders and outliers; a weighted adjustment uses fixed or weighted control points to estimate updated coordinates. Results are stored in adjustment feature classes before they are applied. (Esri, Analyze Parcels By Least Squares Adjustment)

The scoring weights, the gap efforts, and the day rates are planning rules from practice, not Esri numbers, and the page says so.

## What to do next

Email Janaki Gattu at gjanaki360@gmail.com with the use case, the parcel count, and the score, or book a session at https://janakigattu.github.io/ to plan the parcel fabric together.
