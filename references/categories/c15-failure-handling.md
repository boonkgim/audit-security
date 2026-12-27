# C15 · Failure handling

Cover ordinary validation errors, unavailable dependencies and interrupted multi-step work. Coordinate with C10 on diagnostics and C14 on transaction state.

**Evidence to request**

Request error contracts, fallback decisions and sanitised failure and recovery test results.

| Check | Required outcome | Acceptance evidence |
| --- | --- | --- |
| C15.1 | Keep stack traces, internal queries and sensitive data out of client errors. | Existing response fixtures show useful customer guidance and safe support references across HTML and API errors. |
| C15.2 | Maintain access restrictions when identity or policy services are unavailable. | Documented fallback behaviour preserves the agreed protection boundary and explains how legitimate access resumes. |
| C15.3 | Bound retries and preserve consistent state when operations fail. | A failure-case test confirms rollback, safe resumption or explicit reconciliation without duplicate effects. |
| C15.4 | Provide operators with safe diagnostics and a recovery owner. | A sanitised exercise links an error to the right support workflow without disclosing customer details. |

[OWASP guidance](https://cheatsheetseries.owasp.org/cheatsheets/Error_Handling_Cheat_Sheet.html)
