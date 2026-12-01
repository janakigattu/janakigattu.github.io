# ArcGIS Enterprise SSL Certificate Renewal Planner

Your Portal works today. On the morning a certificate expires, nobody signs in, and the error message will not tell you why.

## What it does

List every certificate in the deployment with its expiry date, answer ten readiness checks, and get:

- A renewal readiness score out of 100, with a verdict: Ready to renew on schedule (75+), Renew this month, close the gaps first (50-74), Renew this week (25-49), or Expired or about to expire, renew today (below 25)
- A renewal calendar, soonest first, with the days left and the status of each certificate: Portal, hosting server, ArcGIS Data Store, Web Adaptor, and load balancer
- The gaps to close, each with the fix and the effort in person-days
- A four-phase renewal plan (Inventory every certificate, Order and test the renewals, Cut over component by component, Verify and watch) sized to the effort, with weeks for one person and a team of two
- A ten-item printable checklist, plus the eight renewal steps in order from Esri documentation

Two verdict caps keep the score honest: a certificate that has already expired caps the verdict at Expired or about to expire, renew today, whatever the score says, and an earliest expiry under 30 days caps it at Renew this week. Three presets: County, tidy deployment (100, Ready to renew on schedule, earliest expiry 350 days); City, one cert short (76, capped to Renew this week, earliest expiry 20 days, 2.5 person-days); Department, self-signed and unrecorded (14, Expired or about to expire, renew today, 8.5 person-days).

## How to run it

Open `index.html` in any browser. No backend, no API key, no account. Nothing you type is sent anywhere or stored anywhere.

## Sources

- Esri, "Import a certificate into the portal" (https://enterprise.arcgis.com/en/portal/11.2/administer/windows/import-a-certificate-into-the-portal.htm)
- Esri, "Configure the portal to trust certificates from your certifying authority" (https://enterprise.arcgis.com/en/portal/11.3/administer/windows/configuring-the-portal-to-trust-certificates-from-your-certifying-authority.htm)
- Esri Support, "ArcGIS Enterprise: Invalid SSL Certificates Found. PKIX Path Validation Failed" (https://support.esri.com/en-us/knowledge-base/error-arcgis-enterprise-invalid-ssl-certificates-found--000034232)
- Esri, "Configure ArcGIS Server with the default self-signed certificate" (https://enterprise.arcgis.com/en/server/10.9/administer/windows/configuring-https-only-using-the-default-self-signed-certificate.htm)
- Esri Community, "Questions about updating SSL certificates on 10.8.1" (https://community.esri.com/t5/arcgis-enterprise-questions/questions-about-updating-ssl-certificates-on-10-8/m-p/1231520/highlight/true)
- Prior and next steps on this site: the ArcGIS Enterprise Web Adaptor and Load Balancer Planner settles the front door, the ArcGIS Enterprise Identity Provider Migration Planner moves sign-in to SAML or OpenID Connect, the ArcGIS Enterprise Security Hardening Review covers the rest of the platform, and the ArcGIS Monitor Deployment Planner sets up the watching
- Scoring weights, verdict bands, and effort estimates are planning rules from practice, not Esri numbers.

## Next step

Email Janaki with the earliest expiry date and the score: [gjanaki360@gmail.com](mailto:gjanaki360@gmail.com?subject=SSL%20certificate%20renewal%20plan%20for%20my%20deployment). Or book a session: [janakigattu.github.io](https://janakigattu.github.io/).
