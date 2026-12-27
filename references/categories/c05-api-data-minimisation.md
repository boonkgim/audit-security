# C05 · API data minimisation

Review documented response contracts per caller, purpose and version. Include exports, nested responses, error objects and caches.

**Evidence to request**

Request response schemas, field-level policies and sanitised contract tests for different caller roles.

| Check | Required outcome | Acceptance evidence |
| --- | --- | --- |
| C05.1 | Use explicit response fields instead of exposing persistence models by default. | Contract tests assert the complete permitted field set. Adding an internal model field does not change the response. |
| C05.2 | Limit sensitive values to the minimum needed for each journey. | A masked identifier reaches the client already masked when only a suffix is required. Authorised full-detail journeys remain usable. |
| C05.3 | Apply equivalent field restrictions to related objects and exports. | A role-specific export fixture includes only its approved columns and related fields. |
| C05.4 | Keep personalised responses isolated across accounts and caches. | Documented cache policy and delivery tests establish the intended audience for each representation. |

[OWASP guidance](https://cheatsheetseries.owasp.org/cheatsheets/REST_Security_Cheat_Sheet.html)
