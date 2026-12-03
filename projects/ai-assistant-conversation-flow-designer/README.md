# AI Assistant Conversation Flow Designer

Most assistants are built before anyone draws the conversation. The intents are guessed, the fallback is one dead end, and the handoff makes the user start over. This designer draws the flow first: the intents, the slots, the fallback, and the handoff, and gives you a design score and the plan to build an assistant users can actually use.

## What it does

Pick one of six use cases (GIS helpdesk, permit status lookup, open data questions, service outage updates, internal IT help, field crew support) and say how the conversation is designed today: example phrases per intent, slots captured, fallback behaviour, confirmation before writes, handoff to a person, tone, and how many real user questions were collected. Tick ten readiness checks in four groups (Design, Data, People, Testing). You get:

- A design score out of 100, with the points shown for each area.
- A verdict: Ready to build, Fill the gaps first, Redesign the flow, or Start with the questions.
- Two verdict caps that keep the score honest: a dead-end fallback caps the design at Redesign the flow, and no handoff caps it at Fill the gaps first.
- A flow map for the use case: each intent with what the user says, the slots asked, and what the assistant does, plus the fallback and handoff behaviour in plain words.
- The gaps to close, heaviest first, each with a fix and an effort figure in person-days.
- A four-phase plan sized to the effort, with weeks for one person and for a team of two.
- A ten-item printable checklist.

Three presets are included: a GIS helpdesk that is fully designed (100, Ready to build), a permit status assistant that is half built (56, Fill the gaps first), and an open data assistant starting from scratch (1, Start with the questions).

## How the score works

Example phrases 20, slots 15, fallback 20, confirmation 10, handoff 15, tone 5, sample questions 5, readiness checks 10. Ten to twenty varied example phrases per intent is the starting point most guides give; Rasa's production checklist asks for 75 training examples per intent, with 90 percent from real conversations. The fallback should clarify and offer options, never stop at one dead end. The handoff should carry the transcript and everything already collected, so the user never repeats themselves.

## Sources

Google Conversation Design, error handling; Google Dialogflow implementation tips; Rasa Production Checklist. The orchestration planner plans how assistants pass work to each other, the integration planner connects the assistant to ArcGIS Enterprise, the handoff script builder writes what it says when it hands off, the conversation quality reviewer scores the conversation after it happens, the plain language reviewer measures whether the answer can be read, and the prompt library gives the words to use.

## Run it

Open `index.html` in a browser. No backend, no API key, no account. Nothing you type leaves your browser.

## Contact

Email Janaki Gattu at gjanaki360@gmail.com with the use case, the number of intents, and the score, or book a session at https://janakigattu.github.io/#book.
