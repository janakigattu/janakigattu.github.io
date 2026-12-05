# AI Assistant Prompt and Model Versioning Planner

Someone edited the prompt on a Friday afternoon, the answers changed, and nobody knows what the old wording was.

A working single-file web app that scores how well an AI assistant's prompts and models are versioned. Pick one of six assistant types, answer twelve questions across five groups (versioned artefacts, change control, testing before release, traceability, ownership), and get a versioning score out of 100, a verdict, the six changes and how each one is versioned, tested, and rolled back, the three fixes that matter most, a five-phase plan sized to the effort, and a ten-item printable checklist. One open Critical check drops the verdict a full band, whatever the score says. Three presets show the range: a well-run team at 100, a typical team at 86 downgraded to Version it before the next change, and console edits at 8.

The versioning shape follows the LangSmith Prompt Hub pattern: every prompt change is an immutable commit, Staging and Production are named tags on commits, the application pulls the prompt by tag, and rolling back is moving the prod tag back to the last good commit. MLflow's Model Registry works the same way for models: versions are numbered, immutable, and promoted through stages. The weights, verdict bands, and day rates are planning rules from practice, not vendor numbers.

Runs entirely in your browser. No backend, no API key, no account, nothing sent or stored.

## Try it

Live: https://janakigattu.github.io/projects/ai-assistant-prompt-versioning-planner/

## Talk to Janaki

Email Janaki with your score and the change that worries you most: gjanaki360@gmail.com. Or book a session at https://janakigattu.github.io/ and connect on LinkedIn at https://www.linkedin.com/in/janaki-gis-enterprise.
