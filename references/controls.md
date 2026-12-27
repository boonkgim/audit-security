# Control guide

Choose evidence relevant to the product. For a static website, identify which forms, accounts or payments a provider operates. For a web app, separate customer, staff and service responsibilities. For an API, document caller identity and data boundaries. An outsourced control still needs an owner.

| ID | Area | What the owner should be able to demonstrate |
| --- | --- | --- |
| C01 | Input and output | Server-side validation, parameterised queries and context-aware output encoding are part of the relevant design and test contracts. |
| C02 | Secrets | Credentials come from approved secret storage. Rotation, revocation and ownership are documented without exposing values. |
| C03 | Access control | The permission matrix defines which actions each role can perform on each resource. Server-side policies and tests reflect ownership and tenant boundaries. |
| C04 | Least privilege | Application, service, database and deployment identities have documented scopes, review dates and owners. |
| C05 | API data minimisation | Response schemas and test fixtures limit fields to those authorised and needed for the task. |
| C06 | Accounts and sessions | Identity provider settings and tests cover sign-in limits, MFA for privileged access, account recovery, session expiry and revocation. |
| C07 | Deployment settings | Environment templates distinguish production from development. Access to management tools and storage follows the documented policy. |
| C08 | Software supply chain | Dependency and image inventories, build provenance, update ownership and existing advisory records support a repeatable patch process. |
| C09 | Data protection | Documented transport, storage and password protection match the data classification. Key management has an owner. |
| C10 | Detection and privacy | Audit events avoid secrets and unnecessary personal data. Alert ownership, escalation and dated delivery checks cover important events such as bulk exports. |
| C11 | Browser protections | Cookie settings, cross-origin policy, CSRF protections and browser security policies match the app’s authentication and embedding model. |
| C12 | Services and webhooks | Contracts specify authenticated senders, message validation, replay handling and safe retries. Existing tests confirm intended behaviour. |
| C13 | Files and uploads | Approved file types, size limits, private storage, authorised downloads and deletion rules are documented and tested where applicable. |
| C14 | Business transactions | State transitions, approval limits and duplicate handling are defined for sensitive actions such as refunds and exports. |
| C15 | Failure handling | Errors preserve a safe state, give customers a useful response and keep internals private. Recovery behaviour has regression coverage. |
| C16 | Recovery and retention | Backup access, restore exercises, retention schedules, deletion and incident escalation have owners and current records. |

Use the [OWASP Application Security Verification Standard](https://owasp.org/www-project-application-security-verification-standard/) for deeper requirements when requested. These IDs are local to this guide. They do not establish ASVS compliance or a statistical ranking.
