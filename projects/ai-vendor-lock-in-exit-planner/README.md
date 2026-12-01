# AI Vendor Lock-in and Exit Planner

Every vendor contract ends. The question is whether you leave on a plan or pay the exit fee and start over.

## What it does

Say what your AI assistant vendor holds, what the contract says, and whether a replacement is ready, and get:

- An exit readiness score out of 100, with a verdict: Free to move (75+), Move with a plan (50-74), Locked in, negotiate first (25-49), or Trapped, do not sign or renew (below 25)
- The cost of leaving: migration labour plus the parallel running cost, priced from the effort and the monthly rate
- The gaps to close, each with the fix and the effort in person-days
- A table of what the vendor still holds, with the move, rebuild, or archive action for each one
- A five-phase exit plan (Inventory what they hold, Secure the exit terms, Build the replacement, Move the data and prompts, Cut over and close the account) sized to the effort, with weeks for one person and a team of two
- A ten-item printable checklist

Two verdict caps keep the score honest: no usable export of your data cannot reach Free to move or Move with a plan, and prompts that live only in the vendor platform on the vendor's own model cannot reach Free to move, because a prompt tuned to one model can behave very differently on the next. Three presets: Small team, open setup (100, Free to move, $0 to leave); Department, vendor platform (51, Move with a plan, $11,200 to leave); Enterprise, deeply locked in (0, Trapped, $29,600 to leave).

## How to run it

Open `index.html` in any browser. No backend, no API key, no account. Nothing you type is sent anywhere or stored anywhere.

## Sources

- The export test, the benchmark test, and the four-part exit option (portable prompts, your own data and evals, a routing layer, a tested fallback) from Appnovation, "How to Build an AI Strategy Without Vendor Lock-In" (https://www.appnovation.com/insights/ai-strategy-without-vendor-lock-in)
- The eight lock-in clauses and the export test from Black Badger, "Vendor Lock-In Clauses in Software Contracts (2026)" (https://blackbadger.biz/blog/vendor-lock-in-is-a-design-choice-and-here-is-how-to-spot-it-in-a-contract)
- Transition assistance of 30 to 90 days and the 30 day grace period for data retrieval from TermScore, "Transition Assistance Clauses for Offboarding" (https://www.termscore.com/insights/saas-vendor-rights/negotiate-saas-vendor-offboarding-transition-assistance)
- The four kill-switch layers and the exit-strategy duty from Systemics, "Kill-Switch Architecture" (https://systemics.ai/blog/kill-switch-architecture-vendor-lock-in)
- The harness thinking, including the human in charge and the fallback on the third failed call, from Janaki Gattu's LinkedIn article "Harness Engineering: The Discipline That Separates Working Agents from Expensive Demos" (24 Nov 2026)
- Prior and next steps on this site: the AI Vendor Proposal Scorer scores vendors before you sign, the AI Model Picker for GIS Teams weighs an open model against a vendor model, and the AI Assistant Decommission Planner retires the assistant once you are out
- Scoring weights, verdict bands, and effort estimates are planning rules from practice, not vendor numbers. This planner is a planning tool, not legal advice.

## Next step

Email Janaki with the vendor name, the monthly cost, and the score: [gjanaki360@gmail.com](mailto:gjanaki360@gmail.com?subject=AI%20vendor%20exit%20plan%20for%20my%20team). Or book a session: [janakigattu.github.io](https://janakigattu.github.io/).
