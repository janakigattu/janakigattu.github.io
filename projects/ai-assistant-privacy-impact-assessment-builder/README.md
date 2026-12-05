# AI Assistant Privacy Impact Assessment Builder

The cheapest privacy problem is the one you find before launch. Answer twelve questions about your assistant and get the DPIA determination, the four required contents drafted, and the gaps to close.

Answer twelve questions across six areas (data types and sensitivity, decisions and effects, scale, storage and sharing, people and process, safeguards) plus two extra trigger checkboxes, and get a score out of 100, a verdict, the DPIA determination under GDPR Article 35, a California ADMT note where it applies, the four required contents of Article 35(7) drafted from your answers, the top 3 gaps with fixes, a phased plan with a person-day estimate, and a printable checklist. Then the gaps to close, the fix plan, and the next step.

## How it works

- Pick a sample assistant or answer from scratch. Three samples, all fictional:
  - Small business internal assistant: 100, Ready to document the DPIA, DPIA probably not required (1 of 9 criteria: new technology only), 0 gaps, 2.0 person-days, 12 of 12 checklist items done.
  - Public agency resident assistant: 51, Close the gaps first, DPIA required in most cases (2 of 9 criteria: large scale, new technology), top gaps data types, decisions, scale, 7.5 person-days, 5 of 12 checklist items done.
  - Hiring screening assistant: 48, Not ready yet, DPIA always required (Article 35(3)(a): profiling with significant effect), 5 of 9 criteria, California ADMT note, top gaps decisions, data types, safeguards, 8.0 person-days, 5 of 12 checklist items done.
- The determination follows the published rules in order: the three cases where a DPIA is always required (Article 35(3)), then the nine high-risk criteria from the WP248 guidelines (two criteria mean a DPIA in most cases), then the probably-not-required case with the reasoning written down. Every AI assistant meets the new technology criterion, so every assistant starts at one.
- Scoring weights are labelled planning rules from practice, not vendor numbers: data types and sensitivity 20, decisions and effects 20, scale 15, storage and sharing 15, people and process 15, safeguards 15. The effort is the score shortfall times 0.15 person-days, with a 2.0-day floor for writing the assessment itself. Phases are 25 percent describe, 20 percent necessity, 25 percent risks, 30 percent measures, and they sum to the effort.
- Verified in Node before publishing: 83 assertions pass, including all three presets with hand-computed scores, verdicts, gaps, effort, and phases, the worst case (0, always required, all three Article 35(3) cases, 9 of 9 criteria, 15.0 person-days), the zero-input case, all six verdict band edges (75, 74, 50, 49), the Article 35(3)(b) and (c) cases singly, the two extra triggers flipping a low-risk assistant to likely required, the ADMT note on ranks plus denies, the draft contents naming the assistant and the review date, and DOM-stub render tests for all three presets.

## How to run it

Open `index.html` in a browser. No backend, no API key, no account. Nothing you type is sent anywhere or stored anywhere.

## Sources

- GDPR Article 35 (data protection impact assessment) and Article 36 (prior consultation). The DPIA must be carried out before processing starts, must contain the four elements in Article 35(7), and must be reviewed at least when the risk changes.
- Article 29 Working Party Guidelines on Data Protection Impact Assessment (WP248 rev.01): the nine high-risk criteria, and the rule that two criteria mean a DPIA in most cases. Endorsed by the European Data Protection Board.
- California Privacy Protection Agency final CCPA regulations on ADMT, risk assessments, and cybersecurity audits, approved September 23, 2025; risk assessment compliance from January 1, 2026, ADMT compliance from January 1, 2027.
- Janaki's Harness Engineering article for the rule behind the safeguards: keep a human in charge of the result, scope write access, and log everything.
- Prior and next steps on this site: the AI Acceptable Use Policy Builder writes the policy this assessment sits under, the Enterprise GIS Governance Scorecard Agent scores the governance around it, the AI Assistant Security Reviewer checks the security measures, and the AI Assistant Data Retention Planner sets the retention rule.

## What to do next

The determination is the starting point, not the assessment. Take the draft to your DPO, or email Janaki with the assistant name, the score, and the determination, and she will tell you which gap to close first: gjanaki360@gmail.com.
