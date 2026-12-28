# C09 · Data protection

Classify credentials by how the application uses them. Apply C09.1 to passwords verified locally. Coordinate with [C06](c06-accounts-and-sessions.md) for issued access tokens and [C02](c02-secrets-and-tokens.md) for credentials the app must retrieve. For outsourced sign-in, request a dated attestation covering the relevant provider service and policy.

**Evidence to request**

Request the classification register, provider policies, password library settings, key custody documentation and sanitised migration results.

| Check | Required outcome | Acceptance evidence |
| --- | --- | --- |
| C09.1 | Use a dedicated salted password hash for locally verified passwords. Keep only the verifier and its parameters. | Library settings and synthetic test records demonstrate unique salts, valid and invalid sign-in behaviour and a supported upgrade path. |
| C09.2 | Protect sensitive traffic with authenticated encrypted transport across documented trust boundaries. | Deployment evidence covers relevant client, service and provider connections, including certificate verification and renewal responsibilities. |
| C09.3 | Protect classified data in storage, replicas, exports and backups according to its risk. | Map each copy to a protection policy and authorised readers. Disk encryption alone cannot establish application-level restrictions. |
| C09.4 | Separate key permissions from data access and plan for rotation and recovery. | A dated rotation or restoration record shows existing protected records remain usable and prior access is retired according to policy. |

## Decision criteria

| Credential | Protection decision | Acceptance evidence |
| --- | --- | --- |
| Locally verified passwords | Use a dedicated password library with a unique random salt per password and a tunable work factor. Prefer Argon2id where supported. Plaintext, reversible encryption and a fast digest alone are unsuitable for password verification. | Record algorithm, policy, configured parameters, library version and evidence of rehash on successful sign-in for legacy records. Existing synthetic tests should cover normal sign-in and reset. |

Treat existing records and new writes separately. Plan library-supported upgrades at successful sign-in or an approved reset for incompatible records. Never propose restoring plaintext as rollback.

Use current project and provider requirements. The [OWASP password guide](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html) lists an Argon2id baseline of 19 MiB, two iterations and one lane. Record the chosen profile and measured service capacity. Consider documented alternatives for regulated or legacy environments.

Related categories include [C02](c02-secrets-and-tokens.md), [C16](c16-recovery-and-retention.md).

[OWASP guidance](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html)
