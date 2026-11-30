# AI Assistant Training Plan Builder

The assistant is live and nobody uses it. Training is not a launch email. It is a plan: who learns what, in which session, and by when. This builder turns a team list into a training plan: a readiness score out of 100, a session plan sized to each group, a week by week schedule, the gaps to close first, and a printable checklist.

## What it does

Say who needs training in four groups (front-line staff, supervisors, GIS analysts, managers): how many people, what they can already do (never used AI, tried it, comfortable), and how they learn (live session, self-serve guide, not planned). Add the champions in place, the trainer hours available per week, five materials checks, and whether feedback runs after every session. The page computes a readiness score out of 100 (groups with a plan 25, trainer time fits 25, materials ready 25, champions 15, feedback 10), a verdict (Ready to train at 75+, Train in waves at 50-74, Fix the gaps first below 50), a per-group session table (hours per person, sessions, trainer hours), a week by week schedule, the top 3 gaps with fixes, an effort estimate in person-days, and a 10-item printable checklist.

Hours per person follow the gap: 4 hours for never used AI, 2 for tried it, 1 for comfortable. Live sessions hold 15 people and take 2 trainer hours each. A self-serve guide takes 1 trainer hour to write and test.

Three presets: Small team (100, Ready to train, 4 sessions, 8 trainer hours, 2 weeks, 1.5 person-days), Department (61, Train in waves, 9 sessions, 17 trainer hours, 5 weeks, 3.5 person-days), Scattered team (47, Fix the gaps first, 1 session, 1 trainer hour, 1 week, 0.8 person-days). Clear all resets the form.

## How to use it

Open `index.html` in a browser. The Small team preset loads first. Pick a preset, or fill in your own numbers, and press "Build my training plan". The score, the sessions, and the gaps appear below. Print the page to keep a copy with the plan.

## What it is not

Nothing is sent or stored anywhere. A production version tracks who actually attended and what they still get wrong, and feeds that back into the next session. Scoring weights, session sizes, and hours per person are planning rules from practice, not vendor numbers.

## Sources

- Harness Engineering, Janaki Gattu, LinkedIn, 24 Nov 2026 (the human in charge, and the third failed call fallback; training is how the human stays in charge)
- AI Change Management Planner, this portfolio (champions, training hours per user, and the adoption forecast this plan feeds into)
- AI Assistant Rollout Planner, this portfolio (15 users per session and 2 trainer hours per session, and the waves this training plan fills)
- AI Assistant Escalation Planner, this portfolio (the escalation path every session must show)

## Try it live

https://janakigattu.github.io/projects/ai-assistant-training-plan-builder/

## Next step

Email Janaki with your team size, your training score, and the group with the biggest gap, and she will tell you what the sessions look like and what they cost: gjanaki360@gmail.com. Or book a session at https://janakigattu.github.io/#book.
