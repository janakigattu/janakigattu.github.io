# AI Document Sensitivity Scanner

Before your documents feed an AI assistant, check what is in them. Paste the text and this scanner finds the personal data, secrets, and restricted details that should never reach a model, with a risk score out of 100 and a redacted copy you can use instead.

## What it does

- Scans pasted text for ten patterns in three severity groups: Social Security numbers, credit card numbers, and API keys and secrets (25 points each); dates of birth and URLs carrying a token or key (15 each); salary or pay figures, street addresses, and employee IDs (10 each); email addresses and phone numbers (5 each).
- Gives a risk score out of 100 (points add up from every match, capped at 100) and a verdict: Safe to use at 0 to 9, Strip before use at 10 to 39, Do not use at 40 and above.
- Shows a findings table with the category, severity, count, examples, and points; the text with every match marked; the three fixes that matter most; and a redacted copy with a Copy button.
- Three presets: a public brochure (0, Safe to use), an internal project memo (35, Strip before use), and an HR roster (100, Do not use). Overlapping matches are counted once: a card number is not also counted as a phone number.
- The scanner looks for patterns, not meaning. A clean scan does not prove a document is safe, so names, job titles, and other identifiers still need a read by a human.

## How to run it

Open `index.html` in any browser. No backend, no API key, nothing you paste is sent or stored.

## Sources

- AI Acceptable Use Policy Builder (the off-limits list this scanner checks against), AI Risk Register Builder, Document Readiness Checker for AI Assistants, Document-Grounded AI Assistant (same portfolio)
- Harness Engineering, the discipline that separates a demo from a production agent (LinkedIn, 24 Nov 2026)

## Next step

Email Janaki with your score and the category that worries you most, or book a session and bring the document set: gjanaki360@gmail.com, https://www.linkedin.com/in/janaki-gis-enterprise
