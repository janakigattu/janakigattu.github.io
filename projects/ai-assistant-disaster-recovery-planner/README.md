# AI Assistant Disaster Recovery Planner

The assistant will go down. The question is whether anyone knows what to do in the first ten minutes. Answer twelve questions about the provider, the knowledge base, the human fallback, and the readiness, and this planner names the recovery score, the recovery time and the recovery point, the six failure scenarios, and the fixes that matter most.

## What it does

Pick the assistant under review from six types (permit questions, open data questions, GIS helpdesk, document intake, field crew assistant, resident services phone line), then answer twelve questions across five groups: Provider (model provider setup, 20 points), Knowledge base (snapshot cadence and a tested restore, 20 points), Human fallback (staffed channel and a tested handoff, 20 points), Data and logs (conversation logs and personal data handling, 15 points), and Readiness (runbook, drill, recovery time and point in writing, on-call person, public notice template, 25 points). Press Plan my recovery.

You get a recovery score out of 100, a verdict (Recoverable at 75 and above, Partly covered at 50 to 74, At risk at 25 to 49, No plan yet below 25), the recovery time objective and the recovery point objective in plain language, a table of the six failure scenarios (provider down, model withdrawn or replaced, knowledge base corrupted or wrong, prompt injection or poisoned content, channel down, cost spike or rate limit) with what breaks, the first action, who acts, and the recovery for each, every open gap with the fix and the effort in person-days, the three fixes that matter most in the order to work in, and a ten-item printable runbook checklist. One provider and nobody to answer the phone drops the verdict a full band, whatever the score says.

## The facts it stands on

- NIST AI Risk Management Framework 1.0 (NIST AI 100-1), January 2023: the four functions Govern, Map, Measure, and Manage. Manage covers incident response, recovery, and communication (MANAGE 4.1 and 4.3) and a mechanism to disengage a system that behaves badly (MANAGE 2.4).
- Recovery time objective and recovery point objective are business continuity terms (ISO 22301): how long the service can be down, and how much work can be lost.
- Janaki Gattu, Harness Engineering: The Discipline That Separates Production AI Agents from Demos, LinkedIn article: the third failed call falls back to a person.
- The weights (20, 20, 20, 15, 25), the verdict bands, the one-band downgrade, the recovery time and point derivations, the day rates, and the fix wording are planning rules from practice, not NIST numbers, and the page says so.

## Run it

Open `index.html` in any browser. No backend, no API key, no account. Nothing you type is sent or stored anywhere. Print gives a clean summary.

## Try it with Janaki

Email Janaki with your score and the scenario that worries you most: [gjanaki360@gmail.com](mailto:gjanaki360@gmail.com?subject=AI%20Assistant%20Disaster%20Recovery%20Plan). Or book a session at [janakigattu.github.io](https://janakigattu.github.io/).
