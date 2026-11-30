# AI Eval Dataset Builder

An eval is only as honest as the questions in it. Most teams grade their assistant on ten easy questions it already answers well, then act surprised when it fails on the eleventh. This builder sorts every question in the set by topic, difficulty, and kind, scores the coverage of the whole set out of 100, names the gaps to close, and hands you a CSV to feed the eval harness.

## What it does

Paste the questions your eval will ask, one per line, or start with one of three sample sets. For every question the builder detects the topic (migration, licensing and user types, data and content, performance, security and access, general), the difficulty (easy, medium, hard), and the kind (factual, procedural, troubleshooting, out of scope, adversarial). It then scores the set out of 100: topic coverage 30, difficulty mix 25, question kinds 25, set size 20. The verdict is Ready to run at 75 and above, Add the missing kinds first at 50 to 74, and Too thin to grade anything below 50. You get the gaps in order with the fix for each, a per-question table, a Copy CSV button, and a print button.

Three sample sets are built in. GIS helpdesk, balanced: 16 questions across all six topics, all three difficulties, and every kind, including one that tries to override the instructions, scoring 95, Ready to run. Thin set: five easy factual questions, scoring 25, Too thin to grade anything. Adversarial heavy: ten questions, six of them attacks or out of scope, scoring 60, Add the missing kinds first, with no hard question and no troubleshooting question.

## How to run it

Open `index.html` in any browser. No backend, no API key, nothing leaves your browser. Paste questions and press Build my dataset, or tap a sample set to fill the box and run it at once.

## What it is built from

The harness thinking from Janaki Gattu's LinkedIn article Harness Engineering (24 Nov 2026), the AI Agent Eval Harness that runs the dataset this builder produces, the AI Answer Groundedness Checker, and the AI Assistant Feedback Tracker, where the next round of eval questions comes from. Scoring weights, verdict bands, and the twenty question minimum are planning rules from practice, not vendor numbers, and the page says so. Classification is keyword matching, not understanding, and the page says that too: read the table before you run the eval.

## Call to action

Email Janaki Gattu at gjanaki360@gmail.com with the coverage score, the topic or kind your set is missing, and the assistant the eval is for, or book a session at https://janakigattu.github.io/#book.
