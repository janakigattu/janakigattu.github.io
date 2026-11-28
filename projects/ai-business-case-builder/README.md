# AI Business Case Builder

The pilot proved the hours. The budget meeting asks for the case in one page: what it costs, what it returns, when it pays for itself, and what could go wrong. This builder takes the pilot's numbers and the risks that apply, and gives back a one-page business case with the ask, the return, the payback, and a go or hold recommendation.

## What it does

- Enter the use case (name, what it does, decision maker, owner), what the pilot proved (hours saved per user per week, users at rollout, expected adoption, loaded hourly rate), what it costs (one-off build, monthly model and hosting, review hours and rate, training hours per user), and the risks that apply (five tick boxes, each with its mitigation).
- Output: a printable one-page business case with the ask (one-off and annual running cost), the return (annual hours saved, gross and net annual value, payback in months, year-one net and ROI), a recommendation (Approve / Approve with conditions / Hold), the risks with mitigations, conditions where they apply, and the assumptions. Copy and Print buttons included.
- Three presets: Small team document intake (1.2 months payback, Approve), Department support assistant (1.9 months, Approve), Regulated citizen-facing assistant (4.1 months, Approve with conditions after the three-risk downgrade). Clear all resets to zero.
- Three or more risks drop the recommendation one band, whatever the money says.

## How it works

- Runs entirely in the browser. No server, no API key, no account, nothing entered leaves the page.
- Annual hours are hours saved x users x adoption x 48 working weeks, priced at the loaded hourly rate. Annual running cost is model and hosting plus review hours. One-off cost is build plus training (users x hours x rate).
- Payback is the one-off cost divided by the monthly net value. The verdict bands are 6 and 12 months. The 48 working weeks and the verdict bands are planning rules from practice, stated on the page. The hours, rates, and costs are yours.

## Sources

- Harness Engineering article (LinkedIn, 24 Nov 2026): judge the pilot on a verifiable outcome.
- AI Pilot ROI Calculator on this portfolio: the payback and ROI maths used here.
- AI Cost Estimator on this portfolio: the monthly model and hosting line.
- AI Risk Register Builder on this portfolio: the five risks and their mitigations.
- AI Assistant Rollout Planner on this portfolio: waves, review capacity, and training.

## Live demo

https://janakigattu.github.io/projects/ai-business-case-builder/

## Next step

Email Janaki with the use case, the payback in months, and the net annual value, and she will check the numbers against the pilot before the budget goes in: gjanaki360@gmail.com, or book a session at https://janakigattu.github.io/#book.
