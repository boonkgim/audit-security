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

[OWASP guidance](https://cheatsheetseries.owasp.org/cheatsheets/Infrastructure_as_Code_Security_Cheat_Sheet.html)
