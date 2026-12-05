# AI Assistant Accessibility Reviewer

The resident who cannot use your assistant does not complain about the model. They phone the office, and the office phones you. Answer twelve checks drawn from WCAG 2.2, and this reviewer names the accessibility score, the gaps ranked by severity, and the three fixes that matter most.

## What it does

Pick the assistant under review from six types (permit questions, open data questions, GIS helpdesk, document intake, field crew assistant, multilingual public assistant), then answer twelve checks, each Yes, No, or Not sure, across the four WCAG principles: Perceivable (contrast 4.5 to 1, no information by colour alone, text alternatives for images, charts, and maps), Operable (keyboard use with a visible focus that is never hidden, 24 by 24 CSS pixel touch targets, no time limit that cuts a user off), Understandable (plain language answers, errors named in words with the fix, sign-in with no memory test or puzzle), and Robust (screen reader announcements of names, roles, states, and new answers, page language set, help in the same place on every page). Press Review my assistant.

You get an accessibility score out of 100, a verdict (Accessible at 85 and above, Fix the critical gaps first at 60 to 84, Not ready for the public below 60), the three fixes that matter most in the order to work in, every open gap with the fix for it, the checks you answered Not sure that still need a real answer, and a ten-item printable checklist. One open Critical check drops the verdict a full band, whatever the score says.

## The facts it stands on

- The checks are WCAG 2.2, the W3C Recommendation of 5 October 2023: contrast 4.5 to 1 for body text and 3 to 1 for large text (1.4.3), no information by colour alone (1.4.1), text alternatives (1.1.1), keyboard operability (2.1.1), visible focus (2.4.7), focus not obscured (2.4.11), target size minimum 24 by 24 CSS pixels (2.5.8), no timing that cuts a user off (2.2.1), errors identified and described in words (3.3.1, 3.3.3), accessible authentication with no cognitive test (3.3.8), names, roles, and values announced (4.1.2), status messages announced (4.1.3), page language set (3.1.1), language of parts (3.1.2), consistent help (3.2.6), and no redundant entry (3.3.7).
- WCAG 2.2 AA means meeting 55 success criteria (31 at Level A, 24 at Level AA). The US Department of Justice ADA Title II rule requires WCAG 2.1 AA, Section 508 names WCAG 2.0 AA, and meeting 2.2 AA meets both. This review checks twelve of the fifty-five criteria, the ones an assistant fails most often.
- Weights (25 points per WCAG principle), the verdict bands, the one-band downgrade for an open Critical check, and the fix wording are planning rules from practice, not W3C numbers, and the page says so.

## Run it

Open `index.html` in any browser. No backend, no API key, no account. Nothing you type is sent or stored anywhere. Print gives a clean summary.

## Try it with Janaki

Email Janaki with your score and your three biggest gaps: [gjanaki360@gmail.com](mailto:gjanaki360@gmail.com?subject=AI%20Assistant%20Accessibility%20Review). Or book a session at [janakigattu.github.io](https://janakigattu.github.io/).
