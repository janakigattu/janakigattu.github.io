# AI Assistant Recall and Rollback Planner

The assistant already shipped the wrong answer. The question now is how fast you can pull it back. Say what went out, how far it spread, and what you can still reach, and this planner gives you a recall readiness score, the recall order, and the time to contain it.

## What it does

Pick what shipped (a wrong answer to staff, a wrong answer to the public, a wrong map or dashboard, a wrong data edit, a wrong access or licence grant), say how many people saw it, how many have already been told, how many downstream copies exist, whether it is still live, and how many hours since it shipped. Tick the five levers you actually have: stop the source or edit the item, retract the published copies, tell the audience, roll back to a version or backup, and a named owner for the recall. You get a score out of 100 (stop the source 20, retract the copies 20, tell the audience 15, rollback version 15, named owner 10, time since shipped 20), a verdict (Contain it now at 75 and above, Recall after the prep at 50 to 74, Too late to recall, limit the damage below 50), the people still exposed, the copies still live, the containment time in hours, the six-step recall order, the gaps to close with the fix and effort for each, a three-phase recall plan sized to the effort, and a ten-item printable checklist.

Two verdict caps keep the score honest. A wrong data edit or a wrong access grant with no version or backup to roll back to cannot score its way to Contain it now, because there is nothing to undo it with. A recall that is still live with no way to stop the source cannot either, because the wrong answer keeps shipping while you recall it.

Three sample cases are built in. Wrong map, caught in an hour: 40 people saw it, 2 copies, every lever in hand, scoring 100, Contain it now, about 3.0 hours to contain. Wrong public answer, spreading: 800 people saw it, 6 copies, no way to stop the source or retract, scoring 25, Too late to recall, limit the damage, about 6.5 hours to contain, 5 gaps, 4.5 person-days to close. Wrong data edit, already stopped: 12 people saw it, all 12 already told, backup in hand, scoring 95, Contain it now, about 2.5 hours to contain.

## How to run it

Open `index.html` in any browser. No backend, no API key, nothing leaves your browser. Pick a sample case or answer it yourself, then press Plan my recall.

## What it is built from

The harness thinking from Janaki Gattu's LinkedIn article Harness Engineering (24 Nov 2026), with the human in charge as the first gate. The human-in-the-loop checker is the step before a recall: it says which decisions a human ever sees before they go out. The failure review is the step after: it turns what shipped into the note, the cause, and the fix. The WebGISDR backup and recovery planner is where the rollback version comes from. Score weights, verdict bands, containment times, and effort estimates are planning rules from practice, not vendor numbers, and the page says so.

## Call to action

Email Janaki Gattu at gjanaki360@gmail.com with the kind of thing that shipped, the recall readiness score, and the first gap to close, or book a session at https://janakigattu.github.io/#book.
