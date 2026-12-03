# AI Assistant Conversation Quality Reviewer

Your users already told you whether the assistant works. They told you in the conversation itself. This reviewer measures one real conversation against ten signals and names the prompts to rewrite first.

## What it does

Paste one real conversation (one turn per line, starting with User: or Assistant:) and get a quality score out of 100, the verdict, the ten-signal table with the points each signal earned, the gaps to close in fix order, a four-phase fix plan with a person-day estimate, and a ten-item printable checklist.

## How it works

- **Ten signals, measured from the text, not guessed:** turn balance 10, reply length 15, clarifying questions 10, honest limits 10, cited specifics 20, handoff offered 10, no repeats 10, next step closing 5, greeting 5, no personal data repeated 5.
- **Cited specifics:** every number, date, and amount the assistant states must name its source in the same turn. Numbers the user gave first do not count. 0 uncited earns 20, 1 to 2 earns 12, 3 to 4 earns 6, 5 or more earns 0.
- **Reply length:** assistant replies averaging 40 to 120 words earn 15, 20 to 39 or 121 to 200 earn 8, anything else earns 3.
- **Verdicts:** Ship this conversation pattern at 75 and above, Coach the assistant at 50 to 74, Rewrite the prompts below 50.
- **One cap keeps the score honest:** if the assistant repeated a phone number, email, or ID back to the user, the verdict caps at Coach the assistant, whatever the score says, because that turn is already a disclosure.
- **Effort:** 1 day to write the review up and assign owners, plus the gap days (privacy 2, uncited specifics 2 for 1 to 2 claims and 3 for 3 or more, most other gaps 1, greeting and closing 0.5 each), split across four phases.

Three presets: GIS helpdesk, good (90, Ship this conversation pattern, 1 gap, 2.0 person-days); Department assistant, mixed (59, Coach the assistant, 6 gaps, 7.5 person-days); Public agent, poor (33, Rewrite the prompts, 8 gaps, 11.0 person-days). Clear all gives 0, Rewrite the prompts, 10 gaps, 12.0 person-days. The three sample conversations are fictional, written for this review.

## Facts it stands on

- Janaki's Harness Engineering article: judge a pilot on a verifiable outcome and keep a human in charge of the result. The signals here are the conversation-level version of that rule: grounded answers, honest limits, a handoff to a person, and nothing the assistant cannot prove.
- Score weights, verdict bands, and effort estimates are planning rules from practice, not vendor numbers, and the page says so.

## How to run it

Open `index.html` in a browser. No backend, no API key, no account. Nothing pasted is sent or stored. Remove names, phone numbers, and emails before you paste a real conversation.

## Call to action

Email Janaki with your assistant name, the score, and the worst conversation: [gjanaki360@gmail.com](mailto:gjanaki360@gmail.com?subject=AI%20assistant%20conversation%20review%20for%20my%20team). Or book a session on the portfolio home page.
