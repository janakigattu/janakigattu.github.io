# AI Assistant Context Budget Planner

One question, half the filing cabinet in the window, and the next question hits the wall.

A working single-file web app that budgets an AI assistant's context window. Pick one of six assistant types, enter the context window and what each slice costs in tokens (system prompt, retrieved knowledge, conversation history, tool outputs), answer twelve questions across four groups (system prompt, retrieved knowledge, conversation history, tool outputs and headroom), and get a context budget score out of 100, a verdict, the budget table with headroom and overflow, the slice to cut first, the three fixes that matter most, a five-phase plan sized to the effort, and a ten-item printable checklist. One open Critical check drops the verdict a full band, whatever the score says, and slices that add up to more than the window cap the verdict at Tighten the budget. Three presets show the range: a well-budgeted public assistant at 100, a typical internal assistant at 62 downgraded to Over budget, and everything pasted in at 17 with 53,000 tokens of overflow.

The budget follows Janaki's Context Engineering article: context is curation, not collection, and the four ingredients are instructions, data, tools, and history. Anthropic's guidance is the same shape: context is a finite resource, recall falls as the window fills, and the work is finding the smallest set of high-signal tokens. The weights, verdict bands, and day rates are planning rules from practice, not vendor numbers.

Runs entirely in your browser. No backend, no API key, no account, nothing sent or stored.

## Try it

Live: https://janakigattu.github.io/projects/ai-assistant-context-budget-planner/

## Talk to Janaki

Email Janaki with your score and the slice that eats your window: gjanaki360@gmail.com. Or book a session at https://janakigattu.github.io/ and connect on LinkedIn at https://www.linkedin.com/in/janaki-gis-enterprise.
