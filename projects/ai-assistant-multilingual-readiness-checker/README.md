# AI Assistant Multilingual Readiness Checker

Half the people your assistant serves do not read English first. Most assistants are built in English and the translation is an afterthought, so the residents who need the service most get the worst answers. This checker checks the language plan before you ship it: the detection, the knowledge base, the fallback, the place names, and the testing, and gives you a readiness score and the plan to serve every language your community actually uses.

## What it does

Pick one of six use cases (public GIS helpdesk, permit status lookup, open data questions, service outage updates, field crew support, internal IT help) and say how the assistant handles languages today: the languages needed, how the language is detected, what the knowledge base holds in each language, what the fallback does, how place names and addresses are handled, who tested it, the tone and formality, and the approved terms. Tick ten readiness checks in four groups (Detection, Content, Data, People). You get:

- A readiness score out of 100, with the points shown for each area.
- A verdict: Ready to serve, Fix the gaps first, Redesign the language plan, or Start with the speakers.
- Two verdict caps that keep the score honest: an English-only knowledge base with more than one language needed caps the readiness at Redesign the language plan, and answering in English anyway caps it at Fix the gaps first.
- A language coverage table for the use case, showing what each language actually gets, plus a note on which language to roll out first.
- Five sample questions for the use case, each with what breaks in translation.
- The gaps to close, heaviest first, each with a fix and an effort figure in person-days.
- A four-phase plan sized to the effort, with weeks for one person and for a team of two.
- A ten-item printable checklist.

Three presets are included: a public GIS helpdesk that is fully ready (100, Ready to serve), a permit status lookup that is half built (67, Fix the gaps first), and an open data assistant starting from scratch (1, Start with the speakers).

## How the score works

Detection 15, knowledge base 20, fallback 15, place names and addresses 15, testing 10, tone 5, glossary 10, readiness checks 10. Machine-translating the training phrases alone does not work, because people phrase the same request differently in different languages, so the knowledge base is worth the most points and only natively written content earns the full 20. Detection is worth the full 15 only when it works per message with a manual switch at any time, and the fallback is worth the full 15 only when it answers in the user's language and hands off to a person who speaks it. Survey123 shows the same discipline in forms: translations live in label columns per language, with a default language set on the form, and its auto-translate tool is a beta that is not intended for production.

## Sources

Esri, Manage multiple languages, ArcGIS Survey123 documentation; No Jitter, Decoding Dialogflow: Creating Multilingual Bots; Rotten WiFi, How to Set Up Multilingual Support in an AI Agent. The conversation flow designer designs the conversation itself before it is built, the plain language reviewer scores whether the answer can be read, and the prompt library holds the prompts the assistant runs on.

## Run it

Open `index.html` in a browser. No backend, no API key, no account. Nothing you type leaves your browser.

## Contact

Email Janaki Gattu at gjanaki360@gmail.com with the use case, the languages, and the score, or book a session at https://janakigattu.github.io/#book.
