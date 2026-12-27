# C07 · Production configuration

Distinguish repository defaults, release configuration and effective production settings. Treat managed hosting controls as a separate responsibility.

**Evidence to request**

Request environment templates, deployment attestations, storage access policies and sanitised effective configuration records.

| Check | Required outcome | Acceptance evidence |
| --- | --- | --- |
| C07.1 | Keep development settings and diagnostic pages out of production. | Release evidence confirms production mode, with troubleshooting available only through approved internal channels. |
| C07.2 | Restrict administrative, metrics and diagnostic access to intended operators. | An environment-specific access policy and attestation identify the authorised audience. |
| C07.3 | Make private storage private by default and document intentional publication. | Effective storage policy distinguishes public assets from customer documents. Approved public assets remain available. |
| C07.4 | Separate test and production data, identities and configuration. | Release checks document environment selection, drift review and recovery to a known configuration. |

## Decision criteria

- **Environment selection.** A safe development template does not establish production mode. Tie a sanitised effective-settings record to the actual release.
- **Public content.** Public images may be intentional. Separate the published asset policy from access rules for invoices and customer uploads.
- **Managed services.** Identify who controls each setting. Request the relevant provider attestation when the repository cannot describe effective access.

Related categories include [C04](c04-least-privilege.md), [C11](c11-browser-protections.md).

[OWASP guidance](https://cheatsheetseries.owasp.org/cheatsheets/Infrastructure_as_Code_Security_Cheat_Sheet.html)
