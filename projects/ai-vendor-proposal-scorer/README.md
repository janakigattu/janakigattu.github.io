# AI Vendor Proposal Scorer

Every vendor demo works. The proposal is where the differences hide.

## What it does

Enter up to three vendor proposals for an AI assistant, answer the same six questions for each one, and get a ranked comparison: a score out of 100 per vendor, a shortlist verdict (Shortlist, Ask more questions, or Pass), the questions to ask each vendor in writing, and the first-year cost of each proposal side by side, plus a printable checklist.

## How the score works

Each answer is worth 10, 5, or 0 points, multiplied by the criterion weight. Grounded answers count 25, data handling 20, human review 15, support and SLA 15, integration 10, and exit 15, adding to 100. Verdict: 75 or higher Shortlist, 50 to 74 Ask more questions, below 50 Pass. Vendors rank by score, ties break to the cheaper first-year cost. First-year cost is the one-off cost plus twelve months of the monthly cost. All of those are planning rules from practice, not vendor numbers, and the page says so.

## Run it

Open `index.html` in a browser. No backend, no API key, no account, nothing sent or stored. Three presets show the range: two vendors head to head (Northwind 95 Shortlist, QuickBot 25 Pass), three vendors with one clear winner (Harbor 85, Beacon 75, Summit 35), and one vendor alone (Solo 55, Ask more questions). Print button included.

## Sources

The Harness Readiness Check from Janaki Gattu's article "Harness Engineering: The Discipline That Separates Real AI Agents from Demos" (LinkedIn, 24 Nov 2026). Next steps on this site: the AI Agent Eval Harness tests the groundedness a vendor claims, the AI Risk Register Builder prices the risks a proposal carries, the AI Cost Estimator prices the month after you sign, and the AI Business Case Builder turns the winning proposal into the page the budget meeting reads.

## Talk to Janaki

Email gjanaki360@gmail.com with the vendor names and the scores, or book a session at janakigattu.github.io and score the proposals together.
