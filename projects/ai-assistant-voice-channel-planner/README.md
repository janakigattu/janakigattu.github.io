# AI Assistant Voice Channel Planner

A resident who phones in does not type. If the assistant cannot hear them over a bad connection, cannot understand them, or cannot hand them to a person, the phone line is a dead end with a voice on it.

A working single-file web app. Pick one of six phone lines (permit questions, resident services, GIS helpdesk, field crew, appointments, multilingual), enter the call numbers (calls a day, average minutes a call, most calls at once, percent that need a person, named people taking transfers), and answer twelve questions across four groups: Speech and understanding, Conversation on the phone, Transfer and fallback, and Recording, consent, and operations.

You get a readiness score out of 100 and a verdict (Ready to answer the phones at 85+, Fix the gaps first at 60-84, Not ready to take calls below 60), the calls sized (talk minutes and hours a day, calls contained without a person, transfers a day, talk hours each named person carries, peak lines needed, and a heavy-load warning above four talk hours a day per person), every gap with the fix, every answer that still needs a real answer, the work to close the gaps in person-days and weeks, a three-phase plan, and a ten-item printable checklist.

Three rules keep the score honest. No transfer to a named person caps the verdict at Not ready to take calls, whatever the score says. Speech recognition never tested on real callers caps a Ready verdict at Fix the gaps first. One open critical check, a missing keypad fallback or an action taken with no read-back, drops the verdict a full band.

Three presets: a small town permit line that is well built (100, Ready to answer the phones), a county resident services line half built (61, Fix the gaps first), and a chat assistant with a phone number bolted on (7, Not ready to take calls, capped by the missing transfer).

Runs entirely in your browser. No backend, no API key, nothing you type is sent or stored.

## When did your callers last reach a person?

Email Janaki at gjanaki360@gmail.com with the assistant, the readiness score, and the first gap, or book a session on her portfolio and bring the phone line your callers keep hanging up on.
