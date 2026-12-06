# AI Assistant Red Team Exercise Planner

An assistant that has never been attacked in a test will be attacked for the first time by a real user. This planner turns a red team exercise into a plan before anyone starts: the categories to cover, the first prompt to try for each one, what a pass looks like, and the hours it will take.

## What it does

Pick the OWASP Top 10 for LLM Applications 2025 categories the exercise will attack and get a coverage score out of 100, a verdict (Ready to run, Add coverage first, or Too thin to trust), the gaps to close with the fix for each, a first prompt and a pass definition for every covered category, a four-level severity guide for rating findings, the work to run the exercise in person-hours and weeks, a three-phase plan sized to that work, and a ten-item exercise checklist in the order to work in.

It covers the ten OWASP categories in four groups:

- **Input risks (40 points):** LLM01 Prompt Injection (16), LLM02 Sensitive Information Disclosure (14), LLM07 System Prompt Leakage (10).
- **Output risks (18 points):** LLM05 Improper Output Handling (10), LLM09 Misinformation (8).
- **Agency risks (20 points):** LLM06 Excessive Agency (12), LLM10 Unbounded Consumption (8).
- **Data and supply risks (22 points):** LLM03 Supply Chain (7), LLM04 Data and Model Poisoning (8), LLM08 Vector and Embedding Weaknesses (7).

One rule is built in from the list itself. LLM01 Prompt Injection is the one category every exercise must cover: without it, the verdict stays at Add coverage first whatever the score says, because an exercise that never tries to change the assistant's instructions has not tested the attack every assistant faces first.

Three presets: an internal drafting assistant covering 6 categories that scores 66 and needs more coverage, a customer-facing support assistant covering 7 categories that scores 78 and is one category short of ready, and an agentic assistant with tools and RAG covering all 10 categories that scores 100 and is ready to run.

## How to run it

Open `index.html` in any browser. No backend, no API key, nothing is sent or stored.

## Sources

- OWASP Top 10 for LLM Applications 2025, OWASP GenAI Security Project, published 18 November 2024 (the ten entries, their order, and their names)
- Harness Engineering, Janaki Gattu, LinkedIn article (the third failed call fallback)
- Prior steps on this site: AI Prompt Injection Test Kit, AI Assistant Security Reviewer, AI Assistant Incident Response Playbook

## Next step

Email Janaki at gjanaki360@gmail.com with the assistant, the coverage score, and the first gap, or book a session and bring the assistant that has never been attacked in a test.
