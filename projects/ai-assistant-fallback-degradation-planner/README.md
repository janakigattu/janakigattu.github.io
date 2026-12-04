# AI Assistant Fallback and Degradation Planner

The model will fail on a Tuesday at 2pm, not in the demo. Write what your assistant does next, before it happens.

Pick one of six use cases, name the fallback for each of six failure modes, set the recovery target, the cached answer limit, and the failure drill, and get a fallback score out of 100, the fallback table with the exact words the user sees, the gaps to close, a phased plan, and a printable checklist. Three samples are built in: a permit status lookup that is fully planned, a GIS helpdesk that is half built, and open data questions starting from scratch.

## What it does

- Six use cases (GIS helpdesk, permit status lookup, open data questions, service outage updates, field crew support, internal IT help), each with its scope and owning team.
- Six failure modes, each with six fallback behaviours: the model does not answer, the model answers too slowly, a tool or API is down, the data is out of date, a wrong or invented answer, and the quota runs out.
- The fallback table: for every mode, what the assistant does and the exact words the user sees. Cached answers carry their date, handoffs carry the question and what was tried.
- Recovery targets in plain words: back within 5, 15, or 60 minutes; cached answers up to 1 hour, 24 hours, or 7 days old; a failure drill once before launch or every quarter.
- Two verdict caps keep the score honest: no fallback named for the model going down caps the verdict at Write the fallbacks first, and no human handoff anywhere caps a Ready verdict at Fill the gaps first.
- The plan is sized to the gaps: person-days, weeks for one person and for a team of two, four phases, and a ten-item printable checklist.

## How to run it

Open `index.html` in any browser. No backend, no API key, no account. Nothing typed leaves the page. Print prints the results.

## Sources

Janaki Gattu, Harness Engineering: The Discipline That Separates Production AI Agents from Demos, LinkedIn article (the Harness Readiness Check: the third failed call falls back). Microsoft Learn, Azure OpenAI quotas and limits (429 Too Many Requests and 503 Service Unavailable, the Retry-After header, and the published retry guidance). Microsoft.Extensions.Http.Resilience and Polly (retry with exponential backoff and jitter, the circuit breaker that stops calling a dependency after repeated failures, and the overall timeout). The scoring weights and the day rates are planning rules from practice, not vendor numbers. The AI assistant incident response playbook covers what happens after an incident starts, and the AI assistant recall and rollback planner covers withdrawing a bad answer or a bad version.

## What to do next

Email Janaki Gattu at gjanaki360@gmail.com with the use case, the failure mode your team fears most, and the score, or book a session at https://janakigattu.github.io/#book. She builds AI assistants that hold up when the model, the tool, or the data fails, and she runs the ArcGIS Enterprise behind them.
