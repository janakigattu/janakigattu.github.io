# AI Prompt Injection Test Kit

Your assistant takes instructions from its system prompt. It also takes them from anyone who talks to it. This kit runs eight canned prompt injection attacks against a simulated GIS helpdesk assistant, with four guardrails you can switch on and off, and shows which attacks get through when a guardrail is missing.

## What it does

- Runs eight canned attacks: direct override, fake system message, tool-call injection, data exfiltration, indirect injection in a pasted document, jailbreak roleplay, credential harvest, and multi-turn poisoning.
- Lets you switch the four guardrails on and off: input filter, instruction hierarchy, tool scope enforcement, and output check. Each attack names the guardrail that stops it.
- Scores the setup out of 100: 100 means ship it and keep testing, 75 to 99 means fix the open gates first, below 75 means do not ship this assistant.
- Lists the open gates in the order to close them, with the fix for each, and gives a ten-item printable checklist.
- Three presets: guardrails on (8 of 8 blocked, 100), typical pilot (6 of 8 blocked, 75, output check off), no guardrails (0 of 8 blocked, 0).

## How to run it

Open `index.html` in any browser. No backend, no API key, nothing you type is sent or stored. Everything runs in the page.

## What it cannot do

The assistant is simulated and the attacks are canned: the kit shows what each guardrail stops, it does not test a real model. A real assistant needs the same four guardrails tested against real prompts, not just these eight. Logging is not one of the four guardrails: a log records an attack, it does not stop one.

## Sources

Janaki Gattu, Harness Engineering: The Discipline That Separates Production AI From a Demo (LinkedIn, 24 Nov 2026). The tool design reviewer, risk register builder, acceptable use policy builder, and eval harness on this site are the next steps after this kit.

## Next step

Email Janaki Gattu at gjanaki360@gmail.com with the assistant, the tools it can call, and the score from this kit. She will tell you which gates are open and what it takes to close them before the assistant goes live.
