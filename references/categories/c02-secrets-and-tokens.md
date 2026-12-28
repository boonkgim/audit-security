# C02 · Secrets and tokens

Classify each credential by issuer, purpose, entropy source, retrieval need, storage method and lifetime. Identify who can revoke it. A field name alone cannot establish how values are stored. Account for copies in queues, caches, logs, exports and backups.

**Evidence to request**

Request redacted credential inventories, provider contracts, storage schemas, rotation records and lifecycle test summaries. Never request actual values.

| Check | Required outcome | Acceptance evidence |
| --- | --- | --- |
| C02.1 | Keep reusable service secrets in a managed secret store or equivalent protected facility with scoped access. | Deployment evidence identifies the secret reference and authorised workload. Repository templates contain placeholders only. |
| C02.2 | Keep a verifier for high-entropy opaque tokens used only for equality checks. Never retain raw tokens unnecessarily. | Synthetic issuance and verification tests establish one-time display, verifier-only persistence, successful validation and revocation. |
| C02.3 | Protect retrievable credentials with managed encryption and separate key access. | Only the intended workload can retrieve an outbound credential. The approved integration still operates after rotation. |
| C02.4 | Document who manages each credential type, when it expires or rotates and how to revoke and retire it. | A dated drill or provider record confirms replacement works and retired credentials cease to work within the agreed window. |

## Decision criteria

| Credential | Protection decision | Acceptance evidence |
| --- | --- | --- |
| Customer API key issued by this app | When the server only verifies a high-entropy key, show it once and retain a verifier plus safe identifier, scope and revocation state. | Test records demonstrate verification without recovering the original secret, independent revocation and uninterrupted operation of other keys. |
| OAuth access token, refresh token or API key used by this app as a client | Avoid persistence when possible. When the client must present the original credential again, protect any stored copy. Use a secret manager or authenticated encryption with keys managed separately and workload-scoped access. A digest cannot replace the credential. | Provider and workload evidence supports retrieval, renewal, rotation and revocation without plaintext in logs or exports. |
| MFA authenticator seed or signing key | Use a protected key service or equivalent encrypted storage with tightly scoped use. Separate public verification material from private signing material. | Document who can use or export the key, how replacement works and how recovery is approved. |

For a provider integration, record which credentials the client retains and why. For example, an app may use a short-lived access token in memory while storing its refresh token in a managed secret store. Assess each separately against the [provider’s storage guidance](https://developers.google.com/identity/protocols/oauth2/resources/best-practices).

For issued keys, plan replacement, client transition and revocation. For retrievable credentials, plan protected storage, scoped access and rotation. Escalate suspected disclosure to the incident response contact without copying any secret.

Related categories include [C06](c06-accounts-and-sessions.md), [C09](c09-data-protection.md), [C10](c10-detection-and-privacy.md).

[OWASP guidance](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html)
