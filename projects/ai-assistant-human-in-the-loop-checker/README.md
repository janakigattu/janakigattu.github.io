# AI Assistant Human-in-the-Loop Checker

Your assistant answers a hundred questions a day. How many of them does a human ever see before they go out? Say what the assistant decides, who reviews each decision, and how many hours a week the reviewer has, and this checker names the decisions that ship with no human in front of them.

## What it does

List the eight decisions an assistant makes, from drafting a reply to spending money, say how each one is reviewed (approve before it acts, review after it acts, or no review), say how many times a week the assistant makes each one, and say what the reviewer has: hours per week, a named escalation path, and an audit log. The checker returns:

- A human-in-the-loop score out of 100: the decisions count for 85 (high-risk decisions count three times as much as low-risk ones, review-after counts half), a named escalation path adds 10, an audit log adds 5.
- A verdict: Human in charge at 85 or above, Review after the fact at 50 to 84, Flying blind below 50.
- The review coverage by volume, the high-risk decisions approved before they act, and the review queue in hours a week against the reviewer capacity.
- Every decision that ships with no human in front of it, named, with what happens when it goes wrong.
- The gaps to close in order, each with the fix and the effort in person-days, plus a four-week plan and a ten-item printable checklist.

Three presets are built in: a tight control assistant (100 out of 100), a loose pilot (44 out of 100, most of the volume reviewed but the deletes, the data changes, and the spending unreviewed), and no review at all (0 out of 100).

## The rule the checker enforces

One unreviewed high-risk decision drops the verdict a band, however high the score. A loop that lets a delete, a data change, or a spend ship with no human in front of it is not a loop, whatever the coverage number says. If the score reaches 85 but a high-risk decision is unreviewed, the verdict drops to Review after the fact, and the page says why.

## What the checker does not cover

This checker trusts the volumes you type and the review modes you pick. It does not read the assistant's log, so it cannot catch the decision nobody listed, and it does not time the real approvals, so the 5 minutes for an approval and the 2 minutes for a review after the fact are planning rules from practice. A production version reads the tool-call log, counts the decisions itself, and times the approvals. The page says so plainly.

## Sources

- Janaki Gattu, Harness Engineering (LinkedIn, 24 Nov 2026): the human in charge is the first gate of the harness.
- Janaki Gattu, Agentic AI 09: Human-in-the-Loop Design (LinkedIn article series): the loop is a permanent control with a named owner, a time budget, a clear scope, and authority, and the permit story in it is the reason review-after is not enough for decisions with real consequences.

The review minutes, the score weights, and the verdict bands are planning rules from practice, not vendor numbers, and the page says so where they are used.

## How to run it

Open `index.html` in a browser. No backend, no API key, nothing you type is sent or stored. Print button included.

## Related tools on this site

- AI Assistant Escalation Planner: names the path the reviewer follows when the assistant is wrong.
- AI Agent Tool Design Reviewer: checks the tools the decisions reach.
- AI Agent Eval Harness: grades the answers before they ship.
- AI Assistant Feedback Tracker: where the review findings go.
- AI Assistant Adoption Report: whether anyone is still using the assistant four weeks later.

## Call to action

Email Janaki Gattu with your score and the first unreviewed high-risk decision on the list: gjanaki360@gmail.com. She will tell you which approval step to wire in first and how many reviewer hours the loop honestly needs.
