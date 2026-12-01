# AI Assistant Service Level Agreement Builder

Nobody asks for an SLA until the assistant is down on a Monday morning. Write the promise now, while the assistant is still working, and let the monitoring dashboard hold you to it.

## What it does

Answer ten questions about your AI assistant (name, organisation, users, support hours, availability target, response time target, groundedness target, human review rule, monthly cost ceiling, service owner, escalation contact, review cadence) and get:

- A completeness score out of 100, with a verdict: Ready to sign (75+), Usable with gaps (50-74), or Not ready yet (below 50)
- The gaps to close, each with the fix
- A tailored service level agreement in seven numbered sections (Parties and scope, Service levels, Support hours and response, Accuracy and review, Cost ceiling, Exclusions, Ownership, review, and sign-off), with Copy and Print buttons
- Three presets: Small team internal assistant, Department support assistant, Regulated public service

The availability target is shown as a real downtime allowance for a 30-day month: 99% allows 7 hours 12 minutes down, 99.5% allows 3 hours 36 minutes, 99.9% allows 43 minutes.

## How to run it

Open `index.html` in any browser. No backend, no API key, no account. Nothing you type is sent anywhere or stored anywhere.

## Sources

- The Harness Readiness Check from Janaki Gattu's LinkedIn article "Harness Engineering: The Discipline That Separates Working Agents from Expensive Demos" (24 Nov 2026)
- The targets this SLA names are the numbers the [AI Agent Monitoring Dashboard](https://janakigattu.github.io/projects/ai-agent-monitoring-dashboard/) reports, the groundedness target is graded by the [AI Agent Eval Harness](https://janakigattu.github.io/projects/ai-agent-eval-harness/), and the cost ceiling is priced by the [AI Cost Estimator](https://janakigattu.github.io/projects/ai-cost-estimator/)
- Scoring weights, verdict bands, and the downtime allowances are planning rules from practice, not vendor numbers. The SLA is a starting draft, not a legal document: have your own counsel review it before you sign it.

## Next step

Email Janaki with your assistant name, your availability target, and your completeness score: [gjanaki360@gmail.com](mailto:gjanaki360@gmail.com?subject=AI%20assistant%20SLA%20for%20my%20team). Or book a session: [janakigattu.github.io](https://janakigattu.github.io/).
