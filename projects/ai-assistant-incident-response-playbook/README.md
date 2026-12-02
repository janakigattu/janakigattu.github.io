# AI Assistant Incident Response Playbook

Your assistant just gave a wrong answer to a real customer. The next hour decides whether that is a bad afternoon or a bad month.

Say what happened (wrong answer, personal data in an answer, hallucinated citation, assistant down, biased output, or prompt injection), who it reached, whether it is still happening, and what is ready today, and get the severity (SEV-1 to SEV-4) with the response targets for it, a response readiness score out of 100, the first-hour actions in order, the two messages to send (internal note and user message, both copyable), the gaps to close, a four-phase plan, the five questions for the post-incident review, and a printable checklist.

One verdict cap keeps the score honest: if the assistant cannot be paused and the last change cannot be rolled back, the verdict is Not ready to respond, whatever the score says. If you cannot stop the bleeding, the first hour is spent watching it happen.

Three presets: a wrong answer to a customer (90, Ready to respond, SEV-2), personal data in an answer (35, Not ready to respond, SEV-1), and an assistant down for internal staff only (85, Ready to respond, SEV-3).

The severity rules, response targets (SEV-1: acknowledge in 15 minutes, contain in 1 hour; SEV-2: 1 hour and 4 hours; SEV-3: 4 hours and by end of day; SEV-4: next working day and within 2 working days), score weights, verdict bands, and effort estimates are planning rules from practice, not vendor numbers. This is an incident playbook, not legal advice: if personal data reached people who should not have it, tell your privacy officer or counsel the same day.

Runs entirely in your browser. No backend, no API key, no account. Nothing you type is sent anywhere, stored anywhere, or seen by anyone.

Live demo: https://janakigattu.github.io/projects/ai-assistant-incident-response-playbook/

Built from the harness thinking in Janaki Gattu's LinkedIn article Harness Engineering (24 Nov 2026), with the AI Agent Monitoring Dashboard, the AI Agent Failure Review, the AI Assistant Escalation Planner, the AI Assistant SLA Builder, and the AI Acceptable Use Policy Builder as the prior and next steps on this site.

Email Janaki with the incident type, the severity, and the score: gjanaki360@gmail.com. Or book a session: https://janakigattu.github.io/#book
