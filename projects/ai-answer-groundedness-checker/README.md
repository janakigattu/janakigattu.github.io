# AI Answer Groundedness Checker

An assistant that answers from your documents is only trustworthy when the answer actually comes from the documents. Paste the passages and the answer, and this checker tests every checkable claim in it: the numbers, the dates, the names, and the quoted phrases. Anything it cannot find in the source is flagged, line by line.

## What it does

- Extracts every checkable claim from an assistant's answer: numbers (with value matching, so 2.4 matches 2.40), dates, quoted phrases, and names.
- Tests each claim against the source passages you paste, and shows the matching source line for every grounded claim.
- Scores the answer out of 100: 90 and above means trust it with the usual spot check, 60 to 89 means check the flagged lines first, below 60 means do not use the answer.
- Lists the flagged claims with the fix for each, and gives a ten-item printable checklist for working through them.
- Three presets on the same ArcGIS Enterprise 12.0 upgrade passage: a clean answer (100), an answer that invents numbers (60), and an answer that invents a citation (43).

## How to run it

Open `index.html` in any browser. No backend, no API key, nothing you paste is sent or stored. Everything runs in the page.

## What it cannot do

The checker matches text, it does not understand meaning. A passing check does not prove the answer is right, only that every checkable claim appears in the source. A number the assistant worked out itself will show as not found, and needs a human check. An answer with no numbers, dates, names, or quotes has nothing to test.

## Sources

Janaki Gattu, Harness Engineering: The Discipline That Separates Production AI From a Demo (LinkedIn, 24 Nov 2026). The upgrade facts in the presets come from Esri's published direct-upgrade table, via the ArcGIS Enterprise Upgrade Planner on this site.

## Next step

Email Janaki Gattu at gjanaki360@gmail.com with the answer and the score from this checker. She will tell you whether the flagged claims are real inventions, and what the assistant needs before it goes back live.
