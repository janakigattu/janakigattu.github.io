# AI Assistant Handoff Script Builder

The handoff is the moment your user decides whether the assistant helped or wasted their time. Write the exact words before the first user needs them, so nobody has to invent them mid-conversation.

## What it does

Name the assistant and the receiving team, tick the handoff triggers and what travels with the handoff, set the cover hours, the promised response time, the follow-up channel, and the tone, and get:

- **A readiness score out of 100** with a verdict: Ready to hand off (75+), Usable with gaps (50-74), Not ready yet (below 50)
- **The three scripts, written for your answers:** what the assistant says to the user, the queue note the human sees, and the follow-up message when it is resolved, each with a Copy button
- **The gaps to close** with the fix and the effort for each, plus a 10-item printable checklist

Scoring weights: triggers 25, context 30, team 20, response promise 15, follow-up 10. Two verdict caps keep the score honest: with no team named the verdict cannot rise above Not ready yet, and with fewer than two context items travelling it cannot rise above Usable with gaps. The thresholds, weights, and effort figures are planning rules from practice, stated on the page, not vendor numbers.

## Presets

- **Small team:** GIS Helpdesk to GIS Support, 84, Ready to hand off, 2 gaps, 1.0 person-day.
- **Department:** Permit Questions to Permit Services, 63, Usable with gaps, 3 gaps, 1.5 person-days.
- **Regulated team:** Document Intake with no team named, 11, Not ready yet, 6 gaps, 3.0 person-days.

## How to use it

Open `index.html` in a browser. The Small team preset loads first. Pick a preset, or fill in your own answers, and press "Build my handoff scripts". The score, the three scripts, and the gaps appear below. Print the page to keep a copy with the scripts.

## What it is not

Nothing is sent or stored anywhere. A production version wires the triggers into the assistant itself, so the handoff happens without the user having to ask for it twice. The scripts are templates: bracketed placeholders mark where the live system fills in the trigger that fired and what was done.

## Sources

- Harness Engineering, Janaki Gattu, LinkedIn, 24 Nov 2026 (the Harness Readiness Check: third failed call fallback, the human in charge)
- AI Assistant Escalation Planner (designs the triggers, the team, and the context; this builder writes the words)
- AI Assistant Human-in-the-Loop Checker (which decisions a human approves before they ship)
- AI Assistant Feedback Tracker (what users say when the handoff fails)

## Try it live

https://janakigattu.github.io/projects/ai-assistant-handoff-script-builder/

## Next step

Email Janaki with your assistant name, your score, and your biggest gap, and she will tell you what the fix looks like and what it costs: gjanaki360@gmail.com. Or book a session at https://janakigattu.github.io/#book.
