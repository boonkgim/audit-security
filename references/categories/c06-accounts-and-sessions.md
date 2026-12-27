# C06 · Accounts and sessions

Distinguish local accounts from federated sign-in and browser sessions from API credentials. Apply [storage decisions](../storage.md) to recovery artefacts.

**Evidence to request**

Request identity policy, provider settings, session lifecycle diagrams and existing sign-in, recovery and revocation test results.

| Check | Required outcome | Acceptance evidence |
| --- | --- | --- |
| C06.1 | Enforce sign-in throttling and required MFA, including privileged access. | Policy tests cover rate limits and successful recovery. Provider evidence confirms intended MFA enrolment and enforcement. |
| C06.2 | Bind recovery links to a single purpose and account, with expiry and atomic consumption. | Existing results establish one successful redemption, rejection after expiry or reuse and an approved recovery path. |
| C06.3 | Renew session identifiers at sign-in and privilege changes. Enforce idle and absolute timeouts server-side. | A lifecycle test records session replacement and both timeout boundaries without recording token values. |
| C06.4 | Invalidate sessions on logout and follow the approved revocation policy on reset or suspension. | Results show when active sessions and refresh grants cease to authorise access across devices. |

[OWASP guidance](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html)
