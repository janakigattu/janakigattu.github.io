# AI Model Retirement Planner

**Three of the most-used models retire between November 30 and December 11. Your calls either fail on the date, or land on a different model without an error.**

A working single-file web app. Pick the retiring model, price the replacement on your real usage, and get a readiness score out of 100, the cost change, a re-test plan, and the swap date. Runs entirely in the browser, no backend, no API key.

## What it does

- Names the three retirements that land first: Claude Sonnet 4.5 retires from the Anthropic API on Nov 30, 2026 and requests fail; Gemini 2.5 Flash reroutes silently from Dec 1, 2026 to Gemini 3.5 Flash-Lite; GPT-5 shuts down in the OpenAI API on Dec 11, 2026 and requests fail.
- Prices the replacement on your usage (conversations per day, working days, input and output tokens, cache share) across the three tiers from the AI Cost Estimator, with editable replacement prices.
- Scores the swap out of 100: time to the retirement date (30), eval coverage (25), call-site inventory (15), shadow, canary, and rollback (30). Verdicts: Ready to swap, Swap with a re-test window, Not ready, the date will beat you.
- Names the cutover date (two days before retirement) and the date the work should have started, and says plainly when that date has already passed.
- Warns on the silent reroute: a Gemini 2.5 Flash call still returns 200 after December 1, with a different model answering and a different price on the bill.
- Three presets, one per real retirement, with three different verdicts. A phased swap plan and a ten-item printable checklist.

## How to run it

Open `index.html` in a browser. No server, no build step, no API key. The Print button prints the plan and checklist.

## Sources

- GPT-5, Gemini 2.5, Claude Sonnet 4.5 retirement: what to test (Comet, checked Nov 17, 2026) for the dates, the replacements, and what happens on each date.
- Retiring GPT-4o and other ChatGPT models (OpenAI Help Center).
- The three tier prices from the AI Cost Estimator, checked against provider pricing in late November 2026. Replacement prices are editable on the page, because prices move and providers rename replacements.
- The eval-set method from the AI Agent Eval Harness; the shadow and canary steps from the AI Assistant Rollout Planner; the harness gates from the Harness Engineering article (LinkedIn, 24 Nov 2026).

## What to do next

Email Janaki with the model, its retirement date, and your score, or book a session and bring the eval set. She builds production AI agents for GIS teams and small businesses, and the model underneath is part of the build, not an afterthought.
