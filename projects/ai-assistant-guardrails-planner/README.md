# AI Assistant Guardrails Planner

A guardrail you can switch off is not a guardrail. It is a suggestion with good branding.

Pick the one job the assistant guards, set the five kinds of guardrail (input, output, action, data, cost and time), tick ten readiness checks, and get a score out of 100, a verdict, the five guardrails with what each one means, the Guardrail Check with its six gates passed or failed, the gaps to close heaviest first, a four-phase plan sized to the effort, and a printable checklist.

## How it works

Open `index.html` in any browser. No backend, no API key, no account. Nothing typed leaves the page. Three sample assistants are built in: a permit status lookup that is guarded (100, Ready to run in production), a GIS helpdesk that is half guarded (60, Close the gaps first), and an open data assistant built from scratch (5, Start by taking tools away).

## The scoring

- The job, named: 5 points
- Input guardrails: 15 (enforced in the system), 5 (in the prompt only), 0 (not in place)
- Output guardrails: 15, 5, 0
- Action guardrails: 20 (read-only, proposes edits), 14 (writes to staging), 8 (writes to production with approval), 0 (writes to production directly)
- Data guardrails: 15 (classified, agent sees only what it needs), 7 (classified, agent sees everything), 0 (not classified)
- Cost and time guardrails: 10 (hard ceiling enforced), 4 (ceiling written, not enforced), 0 (no ceiling)
- Ten readiness checks: 2 points each, 20 total

Two verdict caps keep the score honest. An agent that writes to production directly cannot rise above Build the limits first, whatever its score says. A system where nothing is enforced in the system, input, output, and data all prompt-only or missing, cannot rise above Build the limits first either.

## Sources

Janaki Gattu, Guardrails: The Limits That Hold When the Agent Does Not (Agentic AI in Practice, Article 7, published 2026-12-01): the five kinds of guardrail, the Guardrail Check six gates, and the valve story. The Harness article sets the discipline of the run, and the guardrails set the limits it runs inside. The security reviewer, the acceptable use policy builder, the human-in-the-loop checker, the prompt injection test kit, and the incident response playbook are the prior and next steps on this site.

## Talk to Janaki

Email gjanaki360@gmail.com with the use case, the score, and the biggest gap, or book a session to design the limits together.
