# ArcGIS Enterprise Branch Versioning Readiness Planner

Branch versioning is a data decision, not a button click. The registration takes a minute. The preparation decides whether it works.

Answer the release, data prep, and workflow questions and get a readiness score out of 100, the blockers that stop the move, the gaps to close with the fix for each, a five-phase plan, and the effort in person-days.

## What it does

- Geodatabase release (10.5 or earlier, 10.6 to 10.9.1, 11.0 to 11.5, 12.0), current versioning model (not versioned, traditional, traditional move edits to base, already branch versioned), and database platform.
- Counts: datasets to register, datasets missing Global IDs, datasets missing editor tracking (UTC), named versions to recreate, editors.
- What the data must do next: Utility Network, Parcel Fabric, Trace Network, Location Referencing, attribute rules. Each one only works on branch versioning.
- What must keep working: editing in ArcMap, network dataset, terrain dataset, geodatabase replication, direct database editing. Each one is a hard blocker, because it only works on traditional versioning.
- Readiness score out of 100: release 20, data prep 30 (five checks at 6 each), current model 10, workflow fit 20, workflow checks 20 (four checks at 5 each). Verdicts: Ready to register at 75+, Register after the prep at 50-74, Stay on traditional for now below 50 or when a blocker is present.
- Effort in person-days with calendar weeks for one person and a team of two, plus a five-phase plan and a ten-item printable checklist.
- Three presets: Small team moving to web editing (90, Ready to register, 5.4 person-days), Department adding a Utility Network (73, Register after the prep, 39.3 person-days), Large enterprise still editing in ArcMap (42, Stay on traditional for now, blocked on ArcMap access).

## Facts it stands on

- Branch versioning needs an enterprise geodatabase at release 10.6 or later, on SQL Server, Oracle, PostgreSQL, Db2, or SAP HANA.
- Before registering, every dataset needs a Global ID field and editor tracking with UTC. A dataset cannot be registered while it is traditionally versioned or has archiving enabled. Unique indexes on the underlying tables must be removed, and no relationship class may use the ObjectID field as its primary key.
- Registration enables archiving itself and adds GDB_FROM_DATE, GDB_IS_DELETE, GDB_BRANCH_ID, and GDB_ARCHIVE_OID. After registration the minimum client is ArcGIS Pro 2.1, and the data is not accessible in ArcMap.
- Branch versioning has no delta tables and no state tables, so there is no compress step. Versions sit one level below Default, and only one editor works in a named version at a time. Editing goes through feature services only.
- Utility Network, Parcel Fabric, Trace Network, Location Referencing, and attribute rules need branch versioning. Network datasets, terrain datasets, and geodatabase replication can only be traditionally versioned.
- Sources: Esri documentation (Register a dataset as branch versioned; Versioning types), Esri Canada (ArcGIS branch versioning explained).

Effort figures and scoring weights are planning rules from practice, not Esri numbers, and the page says so.

## How to run it

Open `index.html` in a browser. No backend, no API key, nothing typed is sent or stored.

## Next steps

- The Utility Network Tracing Demo runs on branch versioned data and shows what the move unlocks.
- The Enterprise Geodatabase Design Planner sizes the geodatabase the move lands in.
- The ArcGIS Enterprise Upgrade Planner prices the release upgrade the move may need first.
- Email Janaki Gattu at gjanaki360@gmail.com with the geodatabase release, the dataset count, and the score, or book a session at janakigattu.github.io.
