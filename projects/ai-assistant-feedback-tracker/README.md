# AI Assistant Feedback Tracker

The dashboard says 96 percent success. The users say the other 4 percent is the part they remember. This tracker collects what users actually say about an assistant, sorts it by what needs fixing, and names the issue to fix first.

## What it does

Log feedback the way the user said it, in their words, with the assistant, the category, and how many users hit it. The page computes the summary live from the log: total entries, the share that needs fixing (wrong answers, slow answers, confused users), the verdict, the top issue, and the assistant with the most negative feedback. Filter the log by assistant or category, and the fix list updates with it. A category earns a fix when it shows up at least twice; missing features earn one at three or more.

Fourteen sample entries from three assistants (Permit Questions, Document Intake, GIS Helpdesk) are already in the log: 5 Helpful, 3 Wrong answer, 2 Slow or timed out, 1 Confused the user, 3 Missing feature. That gives 6 of 14 needing fixing (43 percent), verdict "Fix the top issue first", top issue Wrong answer (3), most negative assistant a three-way tie at 2 each, resolved to Permit Questions as the first assistant in the list.

## How to use it

Open `index.html` in a browser. The sample log loads with the summary, the table, and the fix list. Use the assistant and category filters to narrow the log. Add feedback with the form at the bottom: pick the assistant, the category, and how many users hit it, write the quote, and press "Add to the log". Copy the summary or print the log with the buttons beside it.

## What it is not

The entries live only in the page while it is open. Nothing is sent or stored anywhere. A production version stores entries in a real store with the assistant name, the date, and the user attached, and routes wrong answers straight to the failure review. The sample entries are invented to show the tracker working, not real user quotes.

## Sources

- Harness Engineering, Janaki Gattu, LinkedIn, 24 Nov 2026 (the Harness Readiness Check)
- AI Agent Monitoring Dashboard (the numbers behind the quotes)
- AI Agent Failure Review (what happens to a wrong answer once it is logged)
- AI Answer Groundedness Checker (testing the answer itself)

Category bands and the two-entry threshold are planning rules from practice, not vendor numbers.

## Try it live

https://janakigattu.github.io/projects/ai-assistant-feedback-tracker/

## Next step

Email Janaki with the top issue in your log and how many times it shows up, and she will tell you what the fix looks like and what it costs: gjanaki360@gmail.com. Or book a session at https://janakigattu.github.io/#book.
