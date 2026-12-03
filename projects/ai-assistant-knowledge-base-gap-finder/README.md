# AI Assistant Knowledge Base Gap Finder

An assistant can only answer from the documents it is given, and the questions your users actually ask are the ones that show what is missing. This finder lists the real questions, lists the real documents, and gives you the coverage, the uncovered questions ranked by how often they are asked, and the write list that closes them.

## What it does

Enter up to six questions in the users own words with how many times each one comes up in a week, up to three documents with their key words, and tick three habits (questions from real logs, a named owner per document, reviewed in the last six months). You get:

- A coverage score out of 100: frequency-weighted question coverage worth 70, the three habits worth 30.
- A verdict: Covered, keep it fresh; Write the missing documents first; Most questions have no answer; or Start with the questions.
- Two verdict caps that keep the score honest: the question asked most often having no document caps the verdict at Write the missing documents first, and no document listed at all caps it at Start with the questions.
- A per-question table: the coverage level, the best document, and the words matched.
- The write list, in volume order: uncovered questions that share a word are grouped into one suggested document, the rest get their own.
- The gaps to close, heaviest first, each with a fix and an effort figure in person-days.
- A four-phase plan sized to the effort, with weeks for one person and for a team of two.
- A ten-item printable checklist.

Three presets are included: a GIS helpdesk that is well covered (100, Covered, keep it fresh), a permit desk that is half covered (48, Most questions have no answer), and a new assistant starting from scratch (0, Start with the questions).

## How the score works

Each question is matched to the document that shares the most words with it, after common words are stripped out. Half the words or more is Covered, a quarter or more is Partial, less is Uncovered. The matching is keyword matching on the words you type: it finds the document that shares the most words with the question, it does not understand meaning, and a covered question still needs a human to read the document before the assistant ships. Uncovered questions cost 1.5 person-days each to write for, partial questions cost 0.5 to expand, and each missing habit costs 0.5.

## Sources

Janaki Gattu, Harness Engineering, LinkedIn, 24 Nov 2026: an assistant must answer from the documents it is given and say so when they do not cover the question. The sample documents are the same three the Document-Grounded AI Assistant Demo answers from. The Document Readiness Checker asks whether the documents are fit, the Knowledge Base Freshness Checker says whether they are still true, and the Groundedness Checker tests one answer line by line.

## Run it

Open `index.html` in a browser. No backend, no API key, no account. Nothing you type leaves your browser.

## Contact

Email Janaki Gattu at gjanaki360@gmail.com with the assistant name, the coverage score, and the uncovered question asked most often, or book a session at https://janakigattu.github.io/#book.
