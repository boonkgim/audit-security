# C06 · Accounts and sessions

Distinguish local and federated sign-in. Separate tokens issued by this service from provider credentials the application must present as a client.

**Evidence to request**

Request identity policy, provider settings, session lifecycle diagrams and existing sign-in, recovery and revocation test results.

| Check | Required outcome | Acceptance evidence |
| --- | --- | --- |
| C06.1 | Enforce sign-in throttling and required MFA, including privileged access. | Policy tests cover rate limits and successful recovery. Provider evidence confirms intended MFA enrolment and enforcement. |
| C06.2 | Bind recovery links to a single purpose and account, with expiry and atomic consumption. | Existing results establish one successful redemption, rejection after expiry or reuse and an approved recovery path. |
| C06.3 | Renew session identifiers at sign-in and privilege changes. Enforce idle and absolute timeouts server-side. | A lifecycle test records session replacement and both timeout boundaries without recording token values. |
| C06.4 | Invalidate sessions on logout and follow the approved revocation policy on reset or suspension. | Results show when active sessions and refresh grants cease to authorise access across devices. |

## Decision criteria

| Credential | Protection decision | Acceptance evidence |
| --- | --- | --- |
| Password reset, invitation, magic link or email verification token | For high-entropy opaque tokens, persist only a verifier such as a digest or keyed MAC. Bind it to the account and purpose. Limit validity and consume once atomically. | Issuance and redemption evidence shows only the verifier persists, no raw link in telemetry, and one successful use within the agreed lifetime. |
| Short numeric codes and recovery codes | Treat low-entropy codes differently from long random tokens. Use an approved protected verifier with appropriate key separation or password hashing, short validity where applicable, attempt limits and single use. | Provider policy and existing tests cover expiry, retry limits, replacement and consumption. |
| Opaque access, session or refresh token issued by this app | For high-entropy values used only for comparison, store a digest or keyed verifier instead of the raw credential. Document any framework-managed recoverable store and its access, expiry and revocation controls. | Session design and provider evidence explain the retained representation. Do not assume framework defaults or infer storage from a cookie name. |
| Signed self-contained access token | Establish whether persistence is needed at all. Signing alone provides no confidentiality. Minimise claims, apply issuer and audience policy and document expiry and revocation. | Policy and test results support claim validation and retirement. Do not require a database hash for a token the service never stores. |

For recovery changes, document the transition for outstanding links and active sessions. Confirm the impact on legitimate users before recommending forced sign-out or re-enrolment. See [OWASP recovery guidance](https://cheatsheetseries.owasp.org/cheatsheets/Forgot_Password_Cheat_Sheet.html).

Related categories include [C02](c02-secrets-and-tokens.md), [C09](c09-data-protection.md), [C11](c11-browser-protections.md).

[OWASP guidance](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html)
