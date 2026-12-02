# AI Assistant Access and Permissions Planner

Your assistant will answer anyone who asks. The question is who should be allowed to ask, and which data the answer is allowed to touch.

Say which staff groups use which assistants and which data each assistant can reach, and get the access matrix (four groups by two assistants, Allowed, Allowed but limited, or Blocked with the reason), a readiness score out of 100, the gaps to close with the fix and the effort for each, a four-phase rollout plan sized to the effort, and a printable checklist.

Two verdict caps keep the score honest: an assistant that reaches Regulated data for a group cleared only for Public data caps the verdict at Do not open yet, and an assistant that changes data with no audit log caps it at Open with guardrails. If anyone can ask and the assistant can reach everything, the access plan is the product, not the paperwork.

Three presets: a small team, tidy (100, Ready to open access, no gaps); a department, mixed (73, Open with guardrails, 5 gaps, 4.5 person-days); a regulated agency, wide open (28, Do not open yet, 12 gaps, 11.5 person-days).

The data levels, score weights, verdict bands, and effort estimates are planning rules from practice, not vendor numbers. This planner sets the access rules; the legal wording still belongs to your privacy officer or counsel.

Runs entirely in your browser. No backend, no API key, no account. Nothing you type is sent anywhere, stored anywhere, or seen by anyone.

Live demo: https://janakigattu.github.io/projects/ai-assistant-access-permissions-planner/

Built from the harness thinking in Janaki Gattu's LinkedIn article Harness Engineering (24 Nov 2026), with the Identity Provider Migration Planner, the Acceptable Use Policy Builder, the Human-in-the-Loop Checker, and the Data Retention Planner as the prior and next steps on this site.

Email Janaki with the assistant names, the staff groups, and the score: gjanaki360@gmail.com. Or book a session: https://janakigattu.github.io/#book
