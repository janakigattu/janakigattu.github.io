# AI Assistant Escalation Planner

The third failed call is where the harness stops and a human starts. If nobody is named to take that call, the user is the one who pays for it. This planner designs the handoff before the first user needs one: the triggers that hand a conversation to a human, the team that takes it, the context that travels with it, and the response time the user is promised.

## What it does

Pick the assistant and the daily volume, tick the six escalation triggers, name the receiving team and its cover, tick what travels with the handoff, and set the promised response time. The page computes an escalation readiness score out of 100 (triggers 30, handoff team 25, context 25, response time 20), a verdict (Ready to hand off at 75+, Hand off with gaps at 50-74, Do not launch yet below 50), an escalation matrix with one row per trigger, a staffing check (expected escalations a day against what the team can take), the top 3 gaps with fixes, an effort estimate in person-days, and a 10-item printable checklist.

Three presets: Small team (100, Ready to hand off, 4 escalations a day against capacity 24), Department (70, Hand off with gaps, 30 escalations a day exactly at capacity), Regulated (20, Do not launch yet, 24 escalations a day against capacity 8, shortfall 16). Clear all resets the form.

## How to use it

Open `index.html` in a browser. The Small team preset loads first. Pick a preset, or fill in your own numbers, and press "Plan my escalation". The score, the matrix, and the gaps appear below. Print the page to keep a copy with the plan.

## What it is not

Nothing is sent or stored anywhere. A production version wires the triggers into the assistant itself, so the handoff happens without the user having to ask for it twice. Scoring weights, the six triggers, and the staffing figures are planning rules from practice, not vendor numbers.

## Sources

- Harness Engineering, Janaki Gattu, LinkedIn, 24 Nov 2026 (the Harness Readiness Check: third failed call fallback, the human in charge)
- AI Assistant Rollout Planner (the review capacity check)
- AI Agent Monitoring Dashboard (the numbers that show an escalation is coming)
- AI Assistant Feedback Tracker (what users say when the handoff fails)

## Try it live

https://janakigattu.github.io/projects/ai-assistant-escalation-planner/

## Next step

Email Janaki with your assistant name, your escalation score, and your biggest gap, and she will tell you what the fix looks like and what it costs: gjanaki360@gmail.com. Or book a session at https://janakigattu.github.io/#book.
