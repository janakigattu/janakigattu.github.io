# AI Assistant Plain Language and Accessibility Reviewer

Your users do not read the answer twice. They read it once, on a phone, in a hurry, and some of them read it with a screen reader.

Paste one assistant answer and get a plain language and accessibility score out of 100, measured from the text itself: the Flesch Reading Ease and Flesch-Kincaid grade, sentence length, active voice, jargon with plain alternatives, long words, whether the answer opens with the question asked, whether anything means something only in colour or in a picture, whether the acronyms are explained, filler, and the closing next step. Then the gaps to close, the fix plan, and a printable checklist.

## How it works

- Paste the user question and one assistant answer, or load a sample.
- The review computes the Flesch Reading Ease (206.835 minus 1.015 times the average words per sentence minus 84.6 times the average syllables per word) and the Flesch-Kincaid grade from the text you paste. Syllable counts are approximate, so the score is a guide, not a grade.
- Ten signals, scored out of 100: reading ease 20, sentence length 15, active voice 10, jargon 10, long words 10, direct answer 10, no colour or picture only meaning 10, acronyms explained 5, no filler 5, next step closing 5.
- Two verdict caps keep the score honest: a reading ease below 30 caps the verdict at Rewrite the answer, and two or more colour or picture only barriers cap it at Rewrite the worst sentences.
- Three sample answers, all fictional and written for the review:
  - GIS helpdesk, plain: 100, Ready for the public, Flesch 96.5, grade 1.9, 0 gaps, 1.0 person-days.
  - Upgrade answer, mixed: 67, Rewrite the worst sentences, Flesch 58.1, grade 14.1, 3 gaps, 5.0 person-days.
  - Public agent, jargon-heavy: 12, Rewrite the answer, Flesch 15.5, grade 22.7, 9 gaps, 10.5 person-days, 12 jargon words, 3 access barriers, 5 unexplained acronyms.
- Verified in Node before publishing: 50 assertions pass, including all three presets with hand-checked scores, verdicts, gaps, and effort, both verdict caps singly, band edges (75, 74, 50, 49), the empty state, the Flesch formula against a known 9-word text, the syllable counter on seven words, phases summing to the effort in every case, and a DOM-stub render test for the good and poor presets.

## How to run it

Open `index.html` in a browser. No backend, no API key, no account. Nothing you paste is sent anywhere or stored anywhere.

## Sources

- The federal plain language rules: write short sentences, use active voice, use short simple words, avoid jargon, minimise abbreviations, and explain an acronym the first time it appears. Plain English starts at a Flesch score of 60; conversational English for the public starts at 80.
- The accessibility checks follow the rule the states publish: plain language is an accessibility requirement, not a style preference, and colour must never be the only way meaning is carried.
- Janaki's Harness Engineering article for the rule behind the review: judge a pilot on a verifiable outcome and keep a human in charge of the result.
- Prior and next steps on this site: the AI Assistant Conversation Quality Reviewer scores a whole conversation, the AI Answer Groundedness Checker checks one answer against its documents, the AI Prompt Library for ArcGIS gives the words that keep an answer plain, and the AI Assistant Human-in-the-Loop Checker sets the approval rule.

## What to do next

The worst sentence in an answer is the prompt to rewrite first, not the average score. Start with the sentence that hides the answer behind jargon, or the one that only makes sense in colour. Email Janaki with your assistant name, the score, and the worst answer, and she will tell you which prompt to rewrite first: gjanaki360@gmail.com.
