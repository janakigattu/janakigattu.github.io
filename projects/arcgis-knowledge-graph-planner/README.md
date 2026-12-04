# ArcGIS Knowledge Graph Planner

**A knowledge graph answers the question your tables cannot: how is this connected to that?** This planner scores a graph before it is built, names the deployment shape, and writes the plan to build it.

## What it does

Pick the one question the graph answers, count the entity types and relationship types, name the properties, count the source systems and how many carry a stable ID, say whether provenance is recorded, choose the graph store, and tick ten readiness checks. The planner returns:

- A readiness score out of 100 (the question 5, the data model 25, identity and provenance 20, storage and deployment 20, readiness checks 30) and a verdict: Ready to build the graph, Close the gaps first, Model it on paper first, or Start with the question.
- Two verdict caps that keep the score honest: no stable ID on any source caps the verdict at Model it on paper first, and no Knowledge Server licence caps a Ready verdict at Close the gaps first.
- The graph model: entity types, relationship types, sources, stable ID coverage, the graph store, and the example entities for the use case.
- The deployment shape: the Knowledge Server site, the graph store on its own machine (32 GB RAM minimum), the Web Adaptor, and the NoSQL machine when the store is user-managed.
- The gaps to close, heaviest first, each with the fix and the effort in person-days, a four-phase plan with weeks for one person and a team of two, and a ten-item printable checklist.

Three presets: Utility assets, ready (100, Ready to build the graph); Permits and applicants, half built (61, Close the gaps first); Incident linking, from scratch (5, Start with the question). Clear all resets to an empty state.

## How to run it

Open `index.html` in any browser. No backend, no API key, no account. Nothing typed leaves the page. Print prints the plan.

## Facts it is built on

- A knowledge graph is structured around entities and the relationships between them; the data model defines the entity types, relationship types, and properties. (Esri, Essential ArcGIS Knowledge vocabulary)
- A knowledge graph is stored in a hosted graph store managed by ArcGIS Knowledge, or in a NoSQL data store: Neo4j from Enterprise 11.1, ArangoDB from 11.2, ArcGIS-managed or user-managed. (Esri, Essential ArcGIS Knowledge vocabulary)
- ArcGIS Knowledge needs a base Enterprise deployment, a federated Knowledge Server site, and a graph store on its own machine. The Knowledge Server licence changed at 11.5. (Esri, Configure ArcGIS Knowledge)
- Graphs are queried with openCypher in ArcGIS Pro investigations and Knowledge Studio, with results in a map or a link chart, and provenance records can be included in the results. (Esri, Query the contents of a knowledge graph; What is new in ArcGIS Knowledge 11.2)
- The graph store minimum of 32 GB RAM comes from Esri's published Data Store system requirements, via the portfolio's sizing estimator.

The scoring weights, the gap efforts, and the day rates are planning rules from practice, not Esri numbers, and the page says so.

## What to do next

Email Janaki Gattu at gjanaki360@gmail.com with the question, the entity count, and the score, or book a session at https://janakigattu.github.io/ to plan the graph together.
