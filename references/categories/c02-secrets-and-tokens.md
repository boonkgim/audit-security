# C02 · Secrets and tokens

Classify every declared credential by purpose, issuer and whether the original value is needed later. Apply the [storage decisions](../storage.md) separately to each class. Password verification belongs to C09.

**Evidence to request**

Request redacted credential inventories, provider contracts, storage schemas, rotation records and lifecycle test summaries. Never request actual values.

| Check | Required outcome | Acceptance evidence |
| --- | --- | --- |
| C02.1 | Keep reusable service secrets in a managed secret store or equivalent protected facility with scoped access. | Deployment evidence identifies the secret reference and authorised workload. Repository templates contain placeholders only. |
| C02.2 | Keep a verifier for high-entropy opaque tokens used only for equality checks. Never retain raw tokens unnecessarily. | Synthetic issuance and verification tests establish one-time display, verifier-only persistence, successful validation and revocation. |
| C02.3 | Protect retrievable credentials with managed encryption and separate key access. | Only the intended workload can retrieve an outbound credential. The approved integration still operates after rotation. |
| C02.4 | Define owner, expiry or rotation policy, emergency revocation and retirement for each class. | A dated drill or provider record confirms replacement works and retired credentials cease to work within the agreed window. |

[OWASP guidance](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html)
