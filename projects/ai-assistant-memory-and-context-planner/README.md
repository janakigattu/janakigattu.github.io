# AI Assistant Memory and Context Planner

**A memory that never fades is not an asset. It is a liability that grows quieter and more confident with age.** This planner scores an AI assistant's memory design before it is built, names the memory design, and writes the plan to build it.

## What it does

Pick the one job the assistant remembers for, count the memories it holds, say how working, episodic, and semantic memory are each handled, say who can write to the memory and how it is scoped, say whether every memory has an owner, a source, and an expiry, say whether verification runs before high-stakes actions, whether the memory can be listed and audited, and whether a stale-memory test has been run, and tick ten readiness checks. The planner returns:

- A readiness score out of 100 (the job 5, the three kinds of memory 25, write control and scope 20, verify and audit 20, readiness checks 30) and a verdict: Ready to give the agent a memory, Close the gaps first, Design it on paper first, or Start with the audit, not the store.
- Two verdict caps that keep the score honest: no owner or expiry on any memory caps the verdict at Design it on paper first, and trusting what the agent remembers without checking caps a Ready verdict at Close the gaps first.
- The memory design: use case and memory count, the three kinds of memory with their notes, write control, scope, retention, correction, verification, audit, and stale-memory test.
- The gaps to close, heaviest first, each with the fix and the effort in person-days, a four-phase plan with weeks for one person and a team of two, and a ten-item printable checklist.

Three presets: Permit status lookup, ready (100, Ready to give the agent a memory); GIS helpdesk, half built (57, Close the gaps first); Open data questions, from scratch (5, Start with the audit, not the store). Clear all resets to an empty state.

## How to run it

Open `index.html` in any browser. No backend, no API key, no account. Nothing typed leaves the page. Print prints the plan.

## Facts it is built on

- Memory comes in three kinds, and each needs different handling. Working memory is what the agent holds during a single run and should live and die with it. Episodic memory is what happened in a specific job: the layer it touched, the approval it got, the workaround that saved the run. Semantic memory is what is generally true: layer names, field mappings, naming conventions, the team's standards. It goes stale most dangerously, because the world changes and the memory does not. (Janaki Gattu, Memory: Why an Agent That Never Forgets Is a Liability, Agentic AI in Practice, Article 5)
- The March exception is the article's opening story: a supervisor granted a one-time exception to publish a map to the public group, and six months later the agent still remembered it as the rule and published unreleased parcel data to the public group. Every exception an agent remembers should carry its context with it: who granted it, why, for which job, and when it stops applying.
- Four mistakes show up again and again: treating memory as storage, never expiring anything, letting anyone write, and never auditing what the agent remembers. Memory is a write path, and every write path needs access control. A note in a layer description, a comment in a ticket, an instruction buried in a document the agent reads: the agent remembers what it read as if it were told.
- The Memory Check has six gates: can you list everything the agent remembers, with its source and its date; does every memory have an owner and an expiry; can a memory be corrected or deleted, and does the correction reach every place the memory is used; is memory separated by who it belongs to; can the agent say what it remembers and why it is acting on it; have you tested the agent with a stale memory. (Janaki Gattu, Memory: Why an Agent That Never Forgets Is a Liability)

The scoring weights, the gap efforts, and the day rates are planning rules from practice, not vendor numbers, and the page says so.

## What to do next

Email Janaki Gattu at gjanaki360@gmail.com with the use case, the memory count, and the score, or book a session at https://janakigattu.github.io/ to design the assistant's memory together.
