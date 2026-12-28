# Control guide

Choose evidence relevant to the product. For a static website, identify which forms, accounts or payments a provider operates. For a web app, separate customer, staff and service responsibilities. For an API, document caller identity and data boundaries. For an outsourced control, identify what the provider handles and what you must verify.

Each category has four numbered checks. Use those checks for decisions. The index only routes the work. For credential storage, route service secrets, API keys and outbound OAuth credentials to C02, issued access tokens, sessions and recovery links to C06, and password hashing to C09. Related categories identify shared decisions. Keep the original check IDs when combining evidence.

| ID | Category reference | Related decisions |
| --- | --- | --- |
| C01 | [Input and output](categories/c01-input-and-output.md) | C05, C13 |
| C02 | [Secrets and tokens](categories/c02-secrets-and-tokens.md) | C06, C09, C10 |
| C03 | [Access control](categories/c03-access-control.md) | C04, C05, C14 |
| C04 | [Least privilege](categories/c04-least-privilege.md) | C03, C07 |
| C05 | [API data minimisation](categories/c05-api-data-minimisation.md) | C03, C10 |
| C06 | [Accounts and sessions](categories/c06-accounts-and-sessions.md) | C02, C09, C11 |
| C07 | [Production configuration](categories/c07-production-configuration.md) | C04, C11 |
| C08 | [Software supply chain](categories/c08-software-supply-chain.md) | C04, C07 |
| C09 | [Data protection](categories/c09-data-protection.md) | C02, C16 |
| C10 | [Detection and privacy](categories/c10-detection-and-privacy.md) | C15, C16 |
| C11 | [Browser protections](categories/c11-browser-protections.md) | C06, C07 |
| C12 | [Services and webhooks](categories/c12-services-and-webhooks.md) | C02, C14 |
| C13 | [Files and uploads](categories/c13-files-and-uploads.md) | C03, C16 |
| C14 | [Business transactions](categories/c14-business-transactions.md) | C03, C12, C15 |
| C15 | [Failure handling](categories/c15-failure-handling.md) | C10, C14 |
| C16 | [Recovery and retention](categories/c16-recovery-and-retention.md) | C09, C10 |

Use the [OWASP Application Security Verification Standard](https://owasp.org/www-project-application-security-verification-standard/) for deeper requirements when requested. These IDs are local to this guide. They do not establish ASVS compliance or a statistical ranking.
