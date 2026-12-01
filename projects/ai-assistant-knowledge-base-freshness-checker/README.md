# AI Assistant Knowledge Base Freshness Checker

A grounded answer from a stale document is still a wrong answer. List the documents your assistant answers from, say when each one was last reviewed, and this checker gives you a freshness score, the stale ones named, and a review schedule that keeps the set honest.

## What it does

List up to six documents with a title, months since the last review, a review cadence in months, whether an owner is named, and whether the assistant still reads from it. Tick the three habits that keep a set fresh: a change log, a written review schedule, and retired documents removed.

You get a freshness score out of 100, a verdict (Fresh enough to trust / Review the stale ones first / Do not trust this knowledge base), a per-document table with the freshness label and the next review date, the gaps to close with the fix for each, an effort estimate in person-days, and a ten-item printable checklist.

## How the score works

Each document is scored on its own dates: reviewed inside its cadence scores 10, up to half as long again scores 6, up to twice the cadence scores 3, past twice the cadence scores 0. The document score is worth 60 of the 100. Ownership is worth 10, shared across the documents listed. The three habits are worth 10 each. One very stale document the assistant still reads from caps the verdict at Review the stale ones first, whatever the score says.

## Three sample sets

- **Tidy GIS team:** four documents, all reviewed on time, every owner named, all three habits in place. Score 100, Fresh enough to trust.
- **Department, mixed:** six documents, two owners missing, no change log, one checklist eight months past a three month review. Score 59, Review the stale ones first.
- **Scattered shared drives:** six documents, most of them years past review, no owners, no schedule, no change log. Score 15, Do not trust this knowledge base.

## Sources

- Harness Engineering, the discipline that separates production AI agents from demos, Janaki Gattu, LinkedIn, 24 Nov 2026. An assistant must answer from the documents it is given and say so when they do not cover the question.
- Document Readiness Checker for AI Assistants, this portfolio. The step before this one: whether the documents are fit to answer from at all.
- AI Answer Groundedness Checker, this portfolio. The step after this one: whether one answer holds up against the documents it cites.
- Document-Grounded AI Assistant Demo, this portfolio. What grounded answers look like when the documents behind them are current.

## How to run it

Open `index.html` in a browser. No backend, no API key, nothing you type leaves the page.

## What to do next

Email Janaki with the document list and the score, and she will tell you which ones to review first and what the review should change. Or book a session at janakigattu.github.io.
