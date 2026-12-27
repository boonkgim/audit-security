# C15 · Failure handling

Cover ordinary validation errors, unavailable dependencies and interrupted multi-step work. Coordinate with C10 on diagnostics and C14 on transaction state.

**Evidence to request**

Request error contracts, fallback decisions and sanitised failure and recovery test results.

| Check | Required outcome | Acceptance evidence |
| --- | --- | --- |
| C15.1 | Keep stack traces, internal queries and sensitive data out of client errors. | Existing response fixtures show useful customer guidance and safe support references across HTML and API errors. |
| C15.2 | Maintain access restrictions when identity or policy services are unavailable. | Documented fallback behaviour preserves the agreed protection boundary and explains how legitimate access resumes. |
| C15.3 | Bound retries and preserve consistent state when operations fail. | A failure-case test confirms rollback, safe resumption or explicit reconciliation without duplicate effects. |
| C15.4 | Provide operators with safe diagnostics and a recovery contact. | A sanitised exercise links an error to the right support workflow without disclosing customer details. |

## Decision criteria

- **Dependency outage.** Record which operations must stop and which may continue under the approved fallback policy. Ask for evidence of both interruption and recovery.
- **Partial writes.** A user-facing error does not establish rollback. Request the resulting state and how pending work is reconciled.
- **Customer support.** Confirm that a safe reference lets support correlate the event without asking the customer for secrets.

Related categories include [C10](c10-detection-and-privacy.md), [C14](c14-business-transactions.md).

[OWASP guidance](https://cheatsheetseries.owasp.org/cheatsheets/Error_Handling_Cheat_Sheet.html)
