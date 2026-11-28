# Document Readiness Checker for AI Assistants

An assistant is only as trustworthy as the documents it answers from. If those documents are out of date, duplicated, or locked in someone's inbox, the assistant will answer with confidence and be wrong. This checker scores a document set before anyone grounds an assistant on it.

## What it does

A guided assessment, ten questions across five areas: format and structure, ownership and freshness, access and sensitivity, coverage, quality and consistency. Each question is worth 10 points, for a score out of 100. The result shows a red, amber, or green status per area, the top three gaps with the fix for each, recommended next steps, the full answer list, and a print button.

Verdicts: 75 and up means ready to ground an assistant on these documents; 50 to 74 means close, with gaps to close first; below 50 means not ready yet.

Three presets show the range: Small team, tidy documents scores 100 (Ready to ground); Department, mixed scores 70 (Fix the gaps first); Scattered shared drives scores 27 (Not ready yet).

## How it works

Single self-contained HTML file. No backend, no API key, no account. Everything runs in the browser, and nothing typed is sent or stored anywhere.

## Grounded in

- Janaki Gattu's article on harness engineering (LinkedIn, 24 Nov 2026): the harness around an agent, what it has to do, and where the human stays in charge. Grounding is one of its gates: an assistant must answer from the documents it is given, and say so when they do not cover the question.
- The Document-Grounded AI Assistant Demo on this portfolio: the demo shows what grounded answers look like, with a citation for every line. This checker is the step before it: whether your documents are fit to ground one.
- The AI Agent Eval Harness: its groundedness tests are the model for question 10, the fixed test set that proves the assistant answers only from the documents.
- The AI Acceptable Use Policy Builder: its off-limits categories are the model for question 6, marking restricted and personal data so it never goes into a prompt.

Scoring weights and verdict bands are planning rules from practice, not vendor numbers, and the page says so.

## Run it

Open `index.html` in a browser, or visit the live demo at https://janakigattu.github.io/projects/document-readiness-checker-for-ai-assistants/

## What to do next

Email Janaki Gattu at gjanaki360@gmail.com with your score and your top gap, or book a session at https://janakigattu.github.io/#book and bring the document set the assistant would answer from.
