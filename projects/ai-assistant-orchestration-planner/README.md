# AI Assistant Orchestration Planner

Five agents worked the same migration on the same night. Each one did its job correctly, and the migration still failed. The failure lived in the gaps between their logs.

Draw your chain of five agents, name the owner of every decision, and get an orchestration readiness score out of 100, the handoff map (what each agent passes to the next), the gaps to close with the fix and the effort for each, a four-phase rollout plan sized to the effort, and a printable checklist.

Two verdict caps keep the score honest: if nothing stops two agents writing to the same thing, the verdict cannot rise above Draw the job before you add agents, and if a failed agent does not stop the others, the verdict cannot rise above Wire the handoffs first. A run that cannot stop cannot be trusted to continue.

Three presets: a migration weekend, wired (100, Ready to run the chain, no gaps); a department, half wired (65, Wire the handoffs first, 8 gaps, 7.0 person-days); five agents, no wiring (20, Five soloists sharing a stage, 12 gaps, 13.0 person-days).

The score weights, verdict bands, and effort estimates are planning rules from practice, not vendor numbers. This planner wires the chain; the models themselves are the agents' job, not this page's.

Runs entirely in your browser. No backend, no API key, no account. Nothing you type is sent anywhere, stored anywhere, or seen by anyone.

Live demo: https://janakigattu.github.io/projects/ai-assistant-orchestration-planner/

Built from Janaki Gattu's LinkedIn article Orchestration: More Agents Means More Coordination, Not More Output (30 Nov 2026), with the AI Agent Eval Harness, the AI Agent Tool Design Reviewer, the Human-in-the-Loop Checker, and the Incident Response Playbook as the prior and next steps on this site.

Email Janaki with the chain, the owner of every decision, and the score: gjanaki360@gmail.com. Or book a session: https://janakigattu.github.io/#book
