# Enterprise Geodatabase Replication Planner

A replica that cannot sync is a copy with a deadline.

A working single-file web app: say what replica type, versioning, and sync you need, and get a replication readiness score out of 100, the replica topology, the sync schedule, the conflict policy, the gaps to close, a four-phase plan, and a printable checklist. Three sample teams, Clear all, and Print.

Built from Esri documentation: the parent must be an enterprise geodatabase and every dataset must come from that one parent; replication is built on traditional versioning, branch versioned data cannot be replicated in any replica type, and data versioned with move edits to base cannot be replicated; one-way and two-way replicas need a GlobalID on every dataset; a two-way or one-way child-to-parent child must be an enterprise geodatabase, while a one-way parent-to-child or checkout child can be a file geodatabase; a checkout replica allows versioned or non-versioned data but never a mix; conflicts are detected during synchronisation on two-way replicas and resolved by the agreed policy.

Runs entirely in the browser. No backend, no API key, no account, nothing typed is sent or stored. Score weights, verdict bands, and effort estimates are planning rules from practice, not vendor numbers.

## How to run it

Open `index.html` in any browser. No build step, no server needed.

## What to do next

Email Janaki with the replica type, the number of sites, and the score: [gjanaki360@gmail.com](mailto:gjanaki360@gmail.com?subject=Geodatabase%20replication%20plan). Or [book a session](https://janakigattu.github.io/#book) and work through the versioning together.
