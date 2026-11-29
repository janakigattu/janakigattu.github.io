# AI Agent Tool Design Reviewer

An agent is only as safe as the tools it can call. List every tool your assistant can use, answer six questions about each one, and get a score out of 100, a verdict, and the fixes that matter most, before the assistant goes live.

## What it does

- Reviews up to six tools against the six gates of the Harness Readiness Check from Janaki's Harness Engineering article: tools and data list, write access scoped, third failed call fallback, isolated execution, cost ceiling, full logging.
- Scores each tool with deductions from 100 (unscoped write access 15 points, non-idempotent write 10, no fallback 10, no isolation 5, no logging 5, plus the cost ceiling at 10). A read-only tool passes the write gates automatically.
- Gives a verdict: Ship it at 85 or above, Fix the tools first at 60 to 84, Do not ship the agent below 60.
- Shows a gate-by-gate table for every tool, the top three fixes with the points each one is worth, and a printable checklist to take to the build.
- Three presets: a GIS read-only helper (100, Ship it), a mixed pilot assistant (71, Fix the tools first), and broad write access (0, Do not ship the agent).

## How to run it

Open `index.html` in any browser. No backend, no API key, nothing you type is sent or stored.

## Sources

- Harness Engineering, the discipline that separates a demo from a production agent (LinkedIn, 24 Nov 2026)
- AI Agent Eval Harness, AI Agent Failure Review, AI Risk Register Builder, AI Acceptable Use Policy Builder (same portfolio)

## Next step

Email Janaki with your tool list and your score, or book a session and bring the tool that worries you most: gjanaki360@gmail.com, https://www.linkedin.com/in/janaki-gis-enterprise
