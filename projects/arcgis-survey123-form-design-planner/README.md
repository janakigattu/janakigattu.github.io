# ArcGIS Survey123 Form Design Planner

Every question you add costs the crew time in the field and costs you data quality. Most Survey123 forms are built by adding questions until the form feels done, and the crew pays for every question that should not be there. This planner designs the form first: the question types, the logic, the offline plan, and the publish, and gives you a design score and the plan to build a form the crew can actually finish.

## What it does

Pick one of six form purposes (asset inspection, damage assessment after a storm, permit application intake, public feedback on a park plan, environmental sampling, work order closeout) and say how the form is designed today: the question types, the logic, the required questions, how calculate and hidden fields are typed, where the form is filled in, the offline plan, the inbox, the versioning, and the testing. Tick ten readiness checks in four groups (Structure, Logic, Field, Publishing). You get:

- A design score out of 100, with the points shown for each area.
- A verdict: Ready to publish, Fix the form first, Redesign the form, or Start with the questions.
- Two verdict caps that keep the score honest: a form filled in offline with no offline plan caps the design at Redesign the form, and no required question caps it at Fix the form first.
- A form outline for the purpose: each question with its type and why it is there, plus a note on whether the question count fits one form or should be split.
- The gaps to close, heaviest first, each with a fix and an effort figure in person-days.
- A four-phase plan sized to the effort, with weeks for one person and for a team of two.
- A ten-item printable checklist.

Three presets are included: an asset inspection form that is fully designed (100, Ready to publish), a permit intake form that is half built (73, Fix the form first), and a damage assessment form starting from scratch (1, Start with the questions).

## How the score works

Question types 15, logic 20, required questions 10, calculate and hidden field types 10, offline plan 15, inbox 10, versioning 5, testing 5, readiness checks 10. A choice list beats a text box for anything with a fixed set of answers, and a decimal beats text for a reading. In XLSForm the columns that carry the design are type, name, label, relevant, constraint, and calculation, and a question hidden by relevant submits only null values. Calculate and hidden questions default to text: typed as integer, sum() adds instead of joining text. The offline score depends on where the form is filled in: an office form needs no offline plan, a field form with signal needs the outbox, and a form filled in offline needs offline map areas plus the outbox. Once a survey is published, the feature layer exists, and changing the form can be complex or impossible, so the version plan matters.

## Sources

Esri, ArcGIS Survey123 Connect documentation; Esri, Publish a survey, ArcGIS Survey123 documentation; Esri, XLSForm essentials, ArcGIS Survey123 documentation. The field data collection planner plans the offline areas, the sync, and the QA before the crew leaves, and the Enterprise GIS health check agent checks the platform the form publishes to.

## Run it

Open `index.html` in a browser. No backend, no API key, no account. Nothing you type leaves your browser.

## Contact

Email Janaki Gattu at gjanaki360@gmail.com with the form purpose, the question count, and the score, or book a session at https://janakigattu.github.io/#book.
