# ArcGIS Enterprise Identity Provider Migration Planner

Your staff already have a login. Move Portal sign-in to it, and one missed step locks the whole organisation out.

A working single-file web app. Say where sign-in stands today and what is ready, and get a readiness score out of 100, a verdict (Ready to federate, Fix the identity gaps first, or Not ready yet), the SAML or OpenID Connect choice, the gaps to close with the fix and the effort for each, a four-phase plan, the eight setup steps in order, and a ten-item printable checklist.

Two caps keep the score honest: no built-in administrator account kept, or no pilot group cutting over first, caps the verdict at Fix the identity gaps first, whatever the score says. Three sample moves are built in: a county on Entra ID with SAML that scores 100, a city on Okta with OpenID Connect that scores 80 and is capped until it runs a pilot, and a department on built-in accounts only that scores 0.

No backend, no API key, nothing typed is sent or stored. Runs entirely in the browser.

## Live demo

https://janakigattu.github.io/projects/arcgis-enterprise-identity-provider-migration-planner/

## Sources

Esri Architecture Center, Decision guide, Enterprise authentication with SAML or OIDC; Esri documentation, Configure OpenID Connect logins, Portal for ArcGIS; Esri documentation, Configure a SAML-compliant identity provider with a portal. Score weights, verdict bands, and effort estimates are planning rules from practice, not Esri numbers.

## Contact

Questions about moving Portal sign-in to your identity provider? Email Janaki Gattu at gjanaki360@gmail.com with the protocol you picked, the IdP, and the score.
