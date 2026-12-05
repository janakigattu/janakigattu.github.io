# AI Assistant A/B Test Planner

An agent that passes its own test has not passed a test. Run two versions on one fixed test set, and get the call on which version ships.

Pick the one job the assistant does, name the one change version B tests, size the test set, say who grades it, enter both versions' results, and get a score out of 100, a verdict, the A/B comparison with the call (Ship B, Keep A, or Too close to call), the test design with what each part means, the Evals Check with its six gates passed or failed, the gaps to close heaviest first, a four-phase plan sized to the effort, and a printable checklist.

## How it works

Open `index.html` in any browser. No backend, no API key, no account. Nothing typed leaves the page. Three sample tests are built in: a zoning agent whose B version is ready to ship (100, Ready to run the test, B beats A 49 to 44), a GIS helpdesk that is half tested (46, Write the test first, too close to call at 15 to 14), and an open data assistant built from scratch (5, Start with fifty questions).

## The scoring

- The job, named: 5 points
- The test set: 25 (size: 15 at fifty questions, 10 at twenty, 5 below twenty; answer key: 10 frozen for every question, 5 for at least half)
- The comparison discipline: 20 (same test set for A and B: 10; one change at a time: 5; an independent grader: 5)
- The four kinds of eval: 20 (golden set, adversarial questions, live sample, regression after every change: 5 each)
- The decision: 10 (a written go or no-go line: 5; a failing score blocks the release: 5, a named-person override in writing: 2)
- Ten readiness checks: 2 points each, 20 total

Two verdict caps keep the score honest. Versions tested on different sets cannot rise above Write the test first, whatever the score says: a score of 47 out of 50 on one test and 49 out of 50 on another means nothing at all. A grader who is the agent itself or a sibling model cannot stay at Ready to run the test: self-grading is a mirror, not a measurement.

## The call

The call needs a gap bigger than the noise on a test this size: the minimum meaningful gap is the larger of 2 and one tenth of the test set (5 on a fifty-question test). B ships only when it beats A by at least that much. A smaller gap is too close to call, and the planner says so instead of picking a winner. The planner also names the confident-but-wrong answers: a wrong answer delivered with certainty costs more than a wrong answer delivered with doubt.

## Sources

Janaki Gattu, Evals: How to Know Whether Your Agent Is Getting Better or Just Getting More Confident (Agentic AI in Practice, Article 8, published 2026-12-03): the four kinds of eval, the Evals Check six gates, the zoning agent story, and the fifty-question starting point. The Harness article sets the discipline of the run, and the eval is the fixed ruler held against it. The eval harness, the eval dataset builder, the prompt injection test kit, and the fallback planner are the prior and next steps on this site.

## Talk to Janaki

Email gjanaki360@gmail.com with the use case, the change version B tests, and the call, or book a session to design the test together.
