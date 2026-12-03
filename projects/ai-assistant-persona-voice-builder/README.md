# AI Assistant Persona and Voice Builder

Users give your assistant a personality whether you planned one or not. This builder writes the voice down first, before a single reply is built.

Pick a use case, name the assistant, set the voice dials (formality, warmth, directness, answer length, jargon, emoji, and whether the greeting says it is an AI assistant), name the audience, and tick ten readiness checks in four groups (Identity 3, Voice 3, Samples 2, Testing 2). The page returns a voice score out of 100, a verdict, the persona card (role, four to six adjectives, a one-paragraph description, do and do-not lists, and the handoff rule), three sample replies written in the voice (the greeting, the I-don't-know, and the handoff), the gaps to close heaviest first with the fix and the effort for each, a four-phase plan sized to the effort with weeks for one person and a team of two, and a ten-item printable checklist. Two verdict caps keep the score honest: a greeting that never says it is an AI assistant caps at Redesign the voice, and technical terms with a public audience caps at Tighten the voice first.

## Presets

- **GIS helpdesk, voice written:** Maple, warm and professional, short plain answers, greeting says it is an AI assistant, all ten checks ticked. Score 100, Ready to write, 0 gaps, 0.0 days.
- **Permit status, half built:** Permit Desk, formal, technical terms with a public audience, disclosure only when asked, five of ten checks ticked. Score 55, Tighten the voice first, 11 gaps, 6.5 days, phases 2.3 / 1.6 / 1.6 / 1.0, weeks 1.3 / 0.7.
- **Open data questions, from scratch:** no name, mixed audience, casual and reserved, detailed technical answers, emoji often, disclosure never, no checks ticked. Score 5, Start with the adjectives, 19 gaps, 11.0 days, phases 3.9 / 2.8 / 2.8 / 1.7, weeks 2.2 / 1.1.

## Grounded in

- Google, Conversation Design (system persona: four to six adjectives and a one-paragraph description; the persona must never make people think they are talking to a human; focus on the user, short simple words, avoid jargon and niceties, use contractions, vary the wording).
- Nielsen Norman Group, The Four Dimensions of Tone of Voice (2016) (formal vs casual, serious vs funny, respectful vs irreverent, matter-of-fact vs enthusiastic; tone changes how users judge friendliness, trustworthiness, and desirability).
- NiCE, Chatbot Conversation Design (persona framework: role, traits with counter-examples, dials for humor, empathy, and formality, sample lines per situation, tone shifts by context, one persona across channels, never claims to be human).
- Beereau, AI agent names and personas (five-line persona: role, tone, do, do not, handoff rule; a name is a label, a role defines authority).

Scoring weights, verdict bands, and effort estimates are planning rules from practice, not vendor numbers. The conversation flow designer draws the conversation this voice speaks in, the plain language reviewer scores whether the answer can be read, the prompt library holds the prompts, the multilingual readiness checker tests the voice in other languages, and the handoff script builder writes what the assistant says when it hands off.

## How to run it

Open `index.html` in any browser. No backend, no API key, no account. Nothing you type is sent anywhere.

## Next step

Email Janaki with the use case, the assistant name, and the score, and she will help you write the voice your users actually hear: gjanaki360@gmail.com. Or book a session at https://janakigattu.github.io/.

Janaki Gattu, Enterprise GIS Consultant. LinkedIn: https://www.linkedin.com/in/janaki-gis-enterprise

## Try it live

https://janakigattu.github.io/projects/ai-assistant-persona-voice-builder/
