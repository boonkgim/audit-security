# C09 · Data protection

Separate password verification from reversible protection of business data. Use the [storage decisions](../storage.md) even when authentication is outsourced.

**Evidence to request**

Request the classification register, provider policies, password library settings, key custody documentation and sanitised migration results.

| Check | Required outcome | Acceptance evidence |
| --- | --- | --- |
| C09.1 | Use a dedicated salted password hash for locally verified passwords. Keep only the verifier and its parameters. | Library settings and synthetic test records demonstrate unique salts, valid and invalid sign-in behaviour and a supported upgrade path. |
| C09.2 | Protect sensitive traffic with authenticated encrypted transport across documented trust boundaries. | Deployment evidence covers relevant client, service and provider connections, including certificate verification and renewal ownership. |
| C09.3 | Protect classified data in storage, replicas, exports and backups according to its risk. | Map each copy to a protection policy and authorised readers. Disk encryption alone cannot establish application-level restrictions. |
| C09.4 | Separate key permissions from data access and plan for rotation and recovery. | A dated rotation or restoration record shows existing protected records remain usable and prior access is retired according to policy. |

[OWASP guidance](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html)
