# AI Assistant Security Reviewer

OWASP lists ten ways an AI assistant can be turned against its own team. Most teams have fixed one of them. This review finds the other nine.

## What it does

Rate your AI assistant against the ten OWASP Top 10 for LLM Applications 2025 risks and get a security posture score out of 100, the verdict, the ten-risk table with the points each risk earned, the gaps to close in heaviest-risk order, a four-phase remediation plan with a person-day estimate, and a ten-item printable checklist.

## How it works

- **The assistant and what it can do:** name, deployment (ArcGIS Enterprise, ArcGIS Online, custom app, vendor hosted), capability (answer questions only, search and summarise, write or edit, run tools, take actions on data), audience (internal team, named partners, public users).
- **Rate the ten risks:** each risk is In place (full points), Partly in place (half points), or Not in place (0). Partly in place is not in place.
- **Score out of 100:** LLM01 Prompt Injection 15, LLM02 Sensitive Information Disclosure 12, LLM03 Supply Chain 8, LLM04 Data and Model Poisoning 8, LLM05 Improper Output Handling 10, LLM06 Excessive Agency 15, LLM07 System Prompt Leakage 8, LLM08 Vector and Embedding Weaknesses 10, LLM09 Misinformation 7, LLM10 Unbounded Consumption 7.
- **Verdicts:** Ready to face users at 75 and above, Fix the top risks first at 50 to 74, Close the gaps before wider use at 25 to 49, Not ready to face users below 25.
- **Two caps keep the score honest:** with prompt injection (LLM01) not in place the verdict caps at Fix the top risks first, because a manipulated assistant follows the attacker's instructions, not yours. With excessive agency (LLM06) not in place and an assistant that can change content, run tools, or take actions on data, the verdict caps at Close the gaps before wider use, because a manipulated assistant with the permissions to act turns a bad answer into an incident. The caps apply least strict first, so when both bite the stricter one wins and both notes are shown.
- **Effort:** 2 days to write the review up and assign owners, plus 2 days per risk not in place and 1 day per risk partly in place, split across four phases.

Three presets: Internal Q&A, reviewed (100, Ready to face users, 0 gaps, 2.0 person-days); Department assistant, half wired (58, Fix the top risks first, 7 gaps, 11.0 person-days); Public agent, starting from scratch (0, Not ready to face users, 10 gaps, 22.0 person-days). Clear all gives 0, Not ready to face users, 10 gaps, 22.0 person-days.

## Facts it stands on

- The OWASP Top 10 for LLM Applications, 2025 edition: LLM01 Prompt Injection, LLM02 Sensitive Information Disclosure, LLM03 Supply Chain, LLM04 Data and Model Poisoning, LLM05 Improper Output Handling, LLM06 Excessive Agency, LLM07 System Prompt Leakage, LLM08 Vector and Embedding Weaknesses, LLM09 Misinformation, LLM10 Unbounded Consumption.
- The 2025 edition is used because it is the edition most testing tools, contracts, and control libraries reference today. The 2026 edition re-ranks the same risk families and renames one entry.
- Score weights, verdict bands, and effort estimates are planning rules from practice, not vendor numbers, and the page says so.

## How to run it

Open `index.html` in a browser. No backend, no API key, no account. Nothing typed is sent or stored.

## Call to action

Email Janaki with your assistant name, what it can do, and your score: [gjanaki360@gmail.com](mailto:gjanaki360@gmail.com?subject=AI%20assistant%20security%20review%20for%20my%20team). Or book a session on the portfolio home page.
