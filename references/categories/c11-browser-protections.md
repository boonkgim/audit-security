# C11 · Browser protections

Identify whether the browser sends credentials automatically and which origins or frames are intentionally supported. Scope browser-only controls out of pure service APIs with a reason.

**Evidence to request**

Request browser session design, response policy templates and existing browser integration results.

| Check | Required outcome | Acceptance evidence |
| --- | --- | --- |
| C11.1 | Set appropriate Secure, HttpOnly, SameSite, domain and path restrictions for session cookies. | Browser results confirm intended scope and expected sign-in, logout and cross-site return flows. |
| C11.2 | Protect state changes that use ambient credentials against cross-site request forgery. | Framework policy and contract tests establish required request validation and preserve intended form submissions. |
| C11.3 | Restrict credentialed cross-origin access to explicitly trusted origins. | Effective policy matches the approved origin list, methods and credentials for each environment. |
| C11.4 | Define script and framing policies suitable for the site. | Evidence distinguishes enforced policies from report-only settings. Required embedded content and accessible workflows continue to function. |

## Decision criteria

- **Browser credentials.** Distinguish cookies attached automatically from explicit authorisation headers. Match the CSRF requirement to each authentication flow.
- **Cross-site sign-in.** Document required identity-provider returns before proposing cookie restrictions. Include sign-in and sign-out regression criteria.
- **Embedding.** An enforced policy and a report-only policy have different effects. Request deployed policy evidence and an approved embedding result.

Related categories include [C06](c06-accounts-and-sessions.md), [C07](c07-production-configuration.md).

[OWASP guidance](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html)
