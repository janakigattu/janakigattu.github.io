# AI Assistant Observability and Tracing Planner

**An agent you cannot watch is an agent you cannot trust, and trust is the only thing that lets it run while you sleep.**

A county GIS team opened its queue one Monday morning and found it empty. That was the problem. A plat recorded on Friday had never appeared, the agent had run without errors, and nobody could say what it had looked at. This planner designs the record that turns a failure into a fix.

## What it does

Pick the assistant's job, say how complete the four records are (what the agent was asked, what it saw, what it did, what it decided and why), run the 2 a.m. test, set retention against the slowest question, and name the run identifier and sampling. You get a score out of 100, a verdict, the record design in plain language, the Morning-After Check (five questions), the gaps to close heaviest first with person-day costs, a four-phase plan with weeks for one person and a team of two, and a ten-item printable checklist with a done count.

Two verdict caps keep the score honest: no run identifier caps the verdict at Build the record first, and records that roll over before the slowest question arrives cap a Ready verdict at Close the gaps first.

## How to run it

Open `index.html` in a browser. No backend, no API key, no account. Nothing you type leaves the page. Three presets show a fully observed GIS helpdesk (100), a half-built permit status assistant (60), and an open data assistant starting from scratch (5). Clear all resets to a blank state. Print prints the results.

## Sources

Janaki Gattu, Observability: The Records That Turn a Failure Into a Fix (Agentic AI in Practice, Article 10, the series finale): the four records every run should leave behind, the 2 a.m. test, the five ways the record goes missing, and the Morning-After Check. Head sampling decides at the start of a trace, tail sampling after the trace is complete: The New Stack, Sampling: the philosopher's stone of distributed tracing, and OpenTelemetry in Production: Tail Sampling and Retention.

## Talk to Janaki

Email gjanaki360@gmail.com with the use case, the Morning-After Check score, and the record that is thinnest, or book a session to design the record together.
